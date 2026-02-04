---
name: query-optimizer
description: "MySQL/MariaDB 쿼리를 EXPLAIN으로 분석하고 최적화합니다"
---

## When to Use

- SQL 쿼리 성능을 분석하고 최적화할 때
- 느린 쿼리를 찾아 개선할 때
- EXPLAIN 결과를 해석하고 개선안을 도출할 때

## 사전 준비

### 환경변수 설정 (예시)

```bash
# ~/.db_config.env 또는 원하는 경로에 설정
export DB_HOST="your-host"
export DB_PORT="3306"
export DB_USER="your-user"
export DB_PASSWORD="your-password"
export DB_NAME="your-database"
```

### 쿼리 파일 형식 (선택)

쿼리를 YAML 파일로 관리하면 체계적인 분석이 가능합니다.

```yaml
# queries.yaml 예시
- name: "사용자 조회"
  description: "활성 사용자 목록 조회"
  sql: |
    SELECT id, name, email
    FROM users
    WHERE status = 'active'
    ORDER BY created_at DESC

- name: "주문 통계"
  description: "일별 주문 통계"
  sql: |
    SELECT DATE(created_at) as date, COUNT(*) as count
    FROM orders
    WHERE created_at >= CURDATE() - INTERVAL 30 DAY
    GROUP BY DATE(created_at)
```

## Workflow

### 1단계: 쿼리 파싱 (YAML 파일 사용 시)

```python
import yaml

# 쿼리 파일 로드
with open('queries.yaml', 'r', encoding='utf-8') as f:
    queries = yaml.safe_load(f)

print(f"총 {len(queries)}개 쿼리 발견")
```

### 2단계: 각 쿼리별 EXPLAIN 분석

```bash
# 환경변수 로드 후 EXPLAIN 실행
source ~/.db_config.env && mysql \
  -h "$DB_HOST" -P "$DB_PORT" \
  -u "$DB_USER" -p"$DB_PASSWORD" \
  "$DB_NAME" -e "EXPLAIN {쿼리}"
```

**분석 기준 (EXPLAIN 컬럼별):**

#### select_type 컬럼 분석 (최우선)

| select_type | 경고 수준 | 의미 | 실행 횟수 |
|-------------|-----------|------|-----------|
| `SIMPLE` | ✅ Good | 단순 SELECT | 1회 |
| `PRIMARY` | ✅ Good | 최외곽 SELECT | 1회 |
| `SUBQUERY` | Warning | 독립 서브쿼리 | 1회 |
| `DEPENDENT SUBQUERY` | **Critical** | 상관 서브쿼리 | **외부행 × N회** |
| `DERIVED` | Warning | 파생 테이블 | 1회 |
| `MATERIALIZED` | Info | 구체화된 서브쿼리 | 1회 (캐시됨) |
| `UNCACHEABLE SUBQUERY` | Critical | 캐시 불가 서브쿼리 | 매번 실행 |

**DEPENDENT SUBQUERY 감지 시:**
- 외부 행 수 × 내부 스캔 행 수 = 총 실행 횟수 계산
- 예: 32,324행 × 224행 = **720만 번 실행**
- 즉시 JOIN으로 재작성 제안 (Tier 1 - 최우선)

```sql
-- Before: DEPENDENT SUBQUERY (720만 번 실행)
SELECT *
FROM order_base ob
WHERE EXISTS (
    SELECT 1 FROM ticket t
    WHERE t.order_id = ob.id  -- 외부 참조 → DEPENDENT
);

-- After: JOIN (1회 실행)
SELECT DISTINCT ob.*
FROM order_base ob
INNER JOIN ticket t ON t.order_id = ob.id;
```

#### type 컬럼 분석

| type | 경고 수준 | 의미 | 권장 조치 |
|------|-----------|------|-----------|
| `ALL` | Critical | Full Table Scan | 인덱스 추가 또는 쿼리 재작성 |
| `index` | Warning | Full Index Scan | 커버링 인덱스 확인 |
| `range` | Info | 범위 스캔 | 범위 좁히기 고려 |
| `ref` | ✅ Good | 인덱스 활용 | 양호 |
| `eq_ref` | ✅ Good | Unique 인덱스 활용 | 최적 |
| `const` | ✅ Excellent | 상수 조회 | 최적 |
| `system` | ✅ Excellent | 시스템 테이블 | 최적 |

#### rows 컬럼 분석

| 조건 | 경고 수준 | 설명 |
|------|-----------|------|
| `> 100000` | Critical | 매우 많은 행 스캔 |
| `> 10000` | Warning | 많은 행 스캔 |
| `> 1000` | Info | 보통 수준 |
| `<= 1000` | ✅ Good | 양호 |

#### filtered 컬럼 분석

| 조건 | 경고 수준 | 의미 |
|------|-----------|------|
| `< 10%` | ✅ Excellent | 효율적 필터링 |
| `10% ~ 50%` | Good | 보통 수준 |
| `> 50%` | Warning | 비효율적 필터링 - WHERE 조건 검토 |
| `100%` | Warning | 필터링 없음 - 조건 누락 가능 |

#### key/possible_keys 분석

| 상태 | 경고 수준 | 의미 |
|------|-----------|------|
| `key = NULL` | Critical | 인덱스 미사용 |
| `possible_keys != NULL && key = NULL` | Warning | 사용 가능 인덱스 있으나 미사용 |
| `possible_keys = NULL && key = NULL` | Critical | 인덱스 자체 없음 |
| `key != NULL` | ✅ Good | 인덱스 정상 사용 |

#### Extra 컬럼 분석 (확장)

| Extra 값 | 경고 수준 | 의미 | 권장 조치 |
|----------|-----------|------|-----------|
| `Using filesort` | Warning | 파일 정렬 발생 | ORDER BY에 인덱스 활용 |
| `Using temporary` | Warning | 임시 테이블 사용 | GROUP BY/ORDER BY 최적화 |
| `Using join buffer (BNL)` | Warning | Block Nested Loop | JOIN 컬럼 인덱스 확인 |
| `Using join buffer (BKA)` | Info | Batched Key Access | 양호 |
| `Full scan on NULL key` | Critical | NULL 키 풀스캔 | 서브쿼리 재작성 |
| `Range checked for each record` | Warning | 레코드별 범위 체크 | JOIN 조건 개선 |
| `Using where` | Info | WHERE 조건 적용 | 정상 |
| `Using index` | ✅ Excellent | 커버링 인덱스 | 최적 |
| `Using index condition` | ✅ Good | Index Condition Pushdown | 양호 |
| `Impossible WHERE` | Info | 결과 없음 확정 | 조건 확인 필요 |
| `Select tables optimized away` | ✅ Excellent | 인덱스만으로 해결 | 최적 |

### 실행 계획 흐름 분석 (핵심)

**EXPLAIN은 "키워드 매칭"이 아닌 "실행 흐름"으로 분석:**

1. **드라이빙 테이블 확인** - 첫 번째 행이 드라이빙 (전체 스캔의 기준)
2. **서브쿼리 실행 횟수 계산** - DEPENDENT면 외부행 × N회
3. **각 단계 처리 행 수 추적** - rows 컬럼 누적 곱
4. **병목 지점 식별** - 가장 큰 rows × 실행횟수 = 병목

#### 예시: DEPENDENT SUBQUERY 분석

```
id  select_type         table  type  rows
1   PRIMARY             gb     ALL   32,324  ← 드라이빙 (풀스캔)
3   DEPENDENT SUBQUERY  t      ref   224     ← 32,324 × 224 = 720만!
```

**문제**: DEPENDENT SUBQUERY가 **720만 번** 실행
**해결**: JOIN으로 재작성 → 1회 실행

#### 예시: 다단계 서브쿼리 분석

```
id  select_type         table  type   rows
1   PRIMARY             a      ALL    10,000  ← 드라이빙
2   DEPENDENT SUBQUERY  b      ref    50      ← 10,000 × 50 = 50만
3   DEPENDENT SUBQUERY  c      ALL    1,000   ← 50만 × 1,000 = 5억!
```

**문제**: 3단계 중첩으로 5억 번 실행 가능
**해결**: 가장 안쪽 서브쿼리부터 JOIN으로 풀어냄

#### 드라이빙 테이블 선택 원칙

| 상황 | 올바른 드라이빙 | 이유 |
|------|----------------|------|
| A(10만행) JOIN B(100행) | B | 작은 테이블이 드라이빙 → 10만번 조회 대신 100번 |
| A(10만행) JOIN B(100행) + WHERE A.col='X' | A (필터 후) | 필터링 후 행 수가 적은 테이블 |
| LEFT JOIN | 왼쪽 테이블 | LEFT JOIN은 왼쪽이 드라이빙 고정 |

### 분석 실행 절차 (필수)

**중요: EXPLAIN 분석 시 반드시 아래 절차를 따르세요**

#### Step 1: EXPLAIN 전체 결과 출력
모든 행을 테이블 형식으로 출력 (첫 행만 보지 않음):
```
id  select_type  table  type  rows  key  Extra
```

#### Step 2: select_type 확인 (최우선)
```python
critical_select_types = ['DEPENDENT SUBQUERY', 'DEPENDENT UNION', 'UNCACHEABLE SUBQUERY']
for row in explain_result:
    if row['select_type'] in critical_select_types:
        print(f"Critical: {row['select_type']} 감지!")
        # 실행 횟수 계산: 외부행 × 내부행
```

#### Step 3: 쿼리 텍스트 패턴 분석
```python
patterns = [
    (r'WHERE\s+DATE\s*\(', 'DATE() in WHERE - 인덱스 미사용'),
    (r'WHERE\s+YEAR\s*\(', 'YEAR() in WHERE - 인덱스 미사용'),
    (r'WHERE\s+MONTH\s*\(', 'MONTH() in WHERE - 인덱스 미사용'),
    (r'WHERE\s+IFNULL\s*\(', 'IFNULL() in WHERE - 인덱스 미사용'),
    (r'WHERE\s+COALESCE\s*\(', 'COALESCE() in WHERE - 인덱스 미사용'),
    (r'GROUP\s+BY\s+DATE\s*\(', 'DATE() in GROUP BY - filesort'),
    (r'ON\s+FIND_IN_SET\s*\(', 'FIND_IN_SET in JOIN - 인덱스 미사용'),
    (r'FIND_IN_SET\s*\(', 'FIND_IN_SET - 인덱스 미사용 (Tier 3)'),
    (r"LIKE\s+'%.*%'", 'LIKE with leading wildcard - 인덱스 미사용'),
]
for pattern, message in patterns:
    if re.search(pattern, query, re.IGNORECASE):
        print(message)

# WHERE 절 DATE() vs SELECT/GROUP BY DATE() 구분
# WHERE DATE(col) = ... → Critical (인덱스 미사용)
# SELECT DATE(col), GROUP BY col → OK (표시용, 성능 영향 없음)
# SELECT DATE(col), GROUP BY DATE(col) → filesort (단, WHERE 범위 조건 있으면 양호)
```

#### Step 4: 드라이빙 테이블 분석
```python
# 첫 번째 테이블이 드라이빙 테이블
first_table = explain_result[0]

if first_table['type'] == 'ALL':
    print(f"드라이빙 테이블 풀스캔 감지")
    print(f"   테이블: {first_table['table']}")
    print(f"   스캔: {first_table['rows']:,}행")

    # WHERE 절에 선택도 높은 조건이 있는지 확인
    if re.search(r"WHERE.*=\s*'[YN]'", query):
        print(f"   제안: STRAIGHT_JOIN으로 조인 순서 변경")
        print(f"   예상: ALL → ref 또는 eq_ref")
```

#### Step 5: 실행 흐름 분석 (복잡한 쿼리)
```
실행 흐름:
1. table1 스캔 (10,000행)
   ↓
2. table2 조인 (각 행당 평균 5행)
   ↓ 총 50,000행 처리
3. table3 조인 (각 행당 평균 100행)
   ↓ 총 5,000,000행 처리 → 병목!

병목: table3 조인에서 폭발적 증가
```

### 3단계: 최적화 기법 적용

---

#### 3.1 SELECT 절 최적화

| 기법 | 변환 전 | 변환 후 | 효과 | Risk |
|------|---------|---------|------|------|
| SELECT * 제거 | `SELECT *` | `SELECT col1, col2` | 네트워크/메모리 감소 | Low |
| COUNT(column) → COUNT(*) | `COUNT(id)` | `COUNT(*)` | NULL 체크 불필요 시 | Low |
| 불필요한 컬럼 제거 | JOIN용 컬럼 SELECT | 제외 | 결과셋 축소 | Low |
| SELECT 1 in EXISTS | `EXISTS (SELECT *)` | `EXISTS (SELECT 1)` | 명시적 최적화 | Low |

---

#### 3.2 JOIN 최적화

| 기법 | 변환 전 | 변환 후 | 효과 | Risk |
|------|---------|---------|------|------|
| **DEPENDENT SUBQUERY → JOIN** | `WHERE x IN (SELECT... 외부참조)` | `JOIN` | **10~100배 개선** | Low |
| **STRAIGHT_JOIN으로 조인 순서 강제** | 잘못된 드라이빙 | `STRAIGHT_JOIN` | 옵티마이저 오판 교정 | Low |
| LEFT → INNER JOIN | `LEFT JOIN ... WHERE b.col IS NOT NULL` | `INNER JOIN` | 불필요한 NULL 처리 제거 | Medium |
| 불필요한 JOIN 제거 | SELECT에서 미사용 테이블 JOIN | JOIN 제거 | 조인 비용 감소 | Medium |
| 서브쿼리 → JOIN | `WHERE x IN (SELECT...)` | `JOIN` | 실행 계획 개선 | Medium |
| 파생 테이블 → HAVING | `JOIN (SELECT ... GROUP BY)` | `HAVING` 활용 | 임시 테이블 생성 회피 | Medium |

**DEPENDENT SUBQUERY → JOIN 변환 (Tier 1 - 최우선):**
```sql
-- Before: DEPENDENT SUBQUERY (외부행 × N회 실행)
SELECT ob.*
FROM order_base ob
WHERE ob.product_id IN (
    SELECT p.id FROM product p
    WHERE p.category_id = ob.category_id  -- 외부 참조!
);

-- After: JOIN (1회 실행)
SELECT DISTINCT ob.*
FROM order_base ob
INNER JOIN product p ON p.id = ob.product_id
    AND p.category_id = ob.category_id;
```

**조인 순서 최적화 (STRAIGHT_JOIN):**

문제 상황 - 옵티마이저가 잘못된 드라이빙 선택:
```
EXPLAIN 결과:
id  table        type  rows    Extra
1   small_table  ALL   1,518   ← 작은 테이블이 드라이빙 (잘못됨)
1   big_table    ref   13      Using where; Using rowid filter
```

해결 - 필터링이 강한 테이블을 드라이빙으로:
```sql
-- Before: 옵티마이저가 잘못된 순서 선택
SELECT ...
FROM small_table st
INNER JOIN big_table bt ON st.id = bt.small_id
WHERE bt.status = 'ACTIVE';  -- big_table에 강한 필터

-- After: STRAIGHT_JOIN으로 순서 강제
SELECT ...
FROM big_table bt
STRAIGHT_JOIN small_table st ON st.id = bt.small_id
WHERE bt.status = 'ACTIVE';
```

**효과:**
- small_table: ALL (1,518행) → eq_ref (1행)
- rowid filter 제거
- **Tier 1 (즉시 적용 가능, Low Risk)**

**LEFT → INNER JOIN 변환 조건:**
```sql
-- 변환 가능: WHERE에서 우측 테이블 NOT NULL 필터링
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id WHERE b.col = 'value';
-- 변환 후
SELECT * FROM a INNER JOIN b ON a.id = b.a_id WHERE b.col = 'value';

-- 변환 불가: 우측 테이블 필터링 없음
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id;
```

---

#### 3.3 WHERE/조건 최적화

| 기법 | 변환 전 | 변환 후 | 효과 | Risk |
|------|---------|---------|------|------|
| 인덱스 컬럼 함수 제거 | `DATE(reg_date) = '2024-01-01'` | `reg_date >= '2024-01-01' AND reg_date < '2024-01-02'` | 인덱스 활용 | Low |
| OR → IN | `col = 'a' OR col = 'b'` | `col IN ('a', 'b')` | 옵티마이저 최적화 유도 | Low |
| OR → UNION ALL | `WHERE a = 1 OR b = 2` | `UNION ALL` 분리 | index_merge 불가 시 | Medium |
| NOT IN → NOT EXISTS | `NOT IN (SELECT...)` | `NOT EXISTS` | NULL 안전 + 성능 개선 | Medium |
| IFNULL 조건절 변환 | `IFNULL(col, 'x') = 'x'` | `col IS NULL OR col = 'x'` | 인덱스 활용 | Low |
| 상수 조건 단순화 | `WHERE 1=1 AND col = 'x'` | `WHERE col = 'x'` | 가독성 | Low |

**WHERE/JOIN/GROUP BY 함수 감지 (인덱스 무력화):**

| 패턴 | 경고 수준 | 문제점 | 개선 방법 |
|------|-----------|--------|-----------|
| `WHERE DATE(col) = ...` | Critical | 인덱스 미사용 | 범위 조건으로 변환 |
| `WHERE YEAR(col) = ...` | Critical | 인덱스 미사용 | 범위 조건으로 변환 |
| `WHERE MONTH(col) = ...` | Critical | 인덱스 미사용 | 범위 조건으로 변환 |
| `WHERE IFNULL(col, x) = ...` | Warning | 인덱스 미사용 | `col IS NULL OR col = ...` |
| `WHERE COALESCE(col, x) = ...` | Warning | 인덱스 미사용 | `col IS NULL OR col = ...` |
| `GROUP BY DATE(col)` | Warning | filesort 발생 | 범위 필터링 선행 |
| `JOIN ON FIND_IN_SET(...)` | Critical | 인덱스 미사용 | 정규화 필요 |
| `WHERE CONCAT(a, b) = ...` | Critical | 인덱스 미사용 | 개별 컬럼 조건 |
| `WHERE col + 1 = ...` | Critical | 인덱스 미사용 | 상수를 우변으로 |

**날짜 함수 변환 예시:**
```sql
-- Before (인덱스 미사용 - DATE 함수)
WHERE DATE(reg_date) = CURDATE()

-- After (인덱스 활용 - 범위 조건)
WHERE reg_date >= CURDATE()
  AND reg_date < DATE_ADD(CURDATE(), INTERVAL 1 DAY)
```

```sql
-- Before (인덱스 미사용 - YEAR/MONTH 함수)
WHERE YEAR(created_at) = 2024 AND MONTH(created_at) = 1

-- After (인덱스 활용 - 범위 조건)
WHERE created_at >= '2024-01-01'
  AND created_at < '2024-02-01'
```

**IFNULL/COALESCE 변환 예시:**
```sql
-- Before (인덱스 미사용)
WHERE IFNULL(status, 'PENDING') = 'PENDING'

-- After (인덱스 활용 가능)
WHERE status IS NULL OR status = 'PENDING'
```

**NOT IN vs NOT EXISTS:**
```sql
-- NOT IN은 NULL이 있으면 결과가 빈 집합
SELECT * FROM a WHERE id NOT IN (SELECT a_id FROM b);  -- b.a_id에 NULL 있으면 위험

-- NOT EXISTS는 NULL 안전
SELECT * FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id);
```

**LIKE 패턴 경고:**
```sql
-- 인덱스 사용 불가 (Warning)
WHERE name LIKE '%keyword%'

-- 인덱스 사용 가능
WHERE name LIKE 'keyword%'

-- FULLTEXT 인덱스 권장 (LIKE '%...%' 빈번 시)
WHERE MATCH(name) AGAINST('keyword')
```

**FIND_IN_SET 경고:**
```sql
-- 비효율적 (Warning) - 정규화 권장
WHERE FIND_IN_SET('value', csv_column)

-- 정규화된 구조로 변경 권장
-- csv_column → 별도 테이블로 분리
```

---

#### 3.4 GROUP BY/ORDER BY 최적화

| 기법 | 변환 전 | 변환 후 | 효과 | Risk |
|------|---------|---------|------|------|
| 불필요한 ORDER BY 제거 | `SELECT COUNT(*) ... ORDER BY col` | ORDER BY 제거 | filesort 제거 | Low |
| HAVING → WHERE 이동 | `HAVING col = 'x'` (비집계) | `WHERE col = 'x'` | 조기 필터링 | Medium |
| 인덱스 순서 일치 | `ORDER BY a DESC, b ASC` | 인덱스 순서 맞춤 | filesort 회피 | Low |
| ORDER BY + LIMIT | `SELECT ... ORDER BY col` (전체) | `LIMIT N` 추가 권장 | 정렬 범위 제한 | Info |

**HAVING → WHERE 이동 조건:**
```sql
-- 변환 가능: 비집계 조건
SELECT dept, COUNT(*) FROM emp GROUP BY dept HAVING dept = 'Sales';
-- 변환 후
SELECT dept, COUNT(*) FROM emp WHERE dept = 'Sales' GROUP BY dept;

-- 변환 불가: 집계 조건
SELECT dept, COUNT(*) cnt FROM emp GROUP BY dept HAVING COUNT(*) > 10;
```

---

#### 3.5 집합 연산 최적화

| 기법 | 변환 전 | 변환 후 | 효과 | Risk |
|------|---------|---------|------|------|
| UNION → UNION ALL | `UNION` | `UNION ALL` | 중복 제거 비용 절감 | High |
| 불필요한 DISTINCT 제거 | `SELECT DISTINCT` | DISTINCT 제거 | PK/UNIQUE 기반 시 불필요 | High |
| EXISTS ↔ IN 변환 | 상황에 따라 | 상황에 따라 | 서브쿼리 성능 개선 | Medium |

**UNION → UNION ALL 변환 조건:**
```sql
-- 변환 가능: 각 SELECT가 상호 배타적 (중복 불가능)
SELECT * FROM orders WHERE status = 'pending'
UNION
SELECT * FROM orders WHERE status = 'completed';
-- status가 단일 값이면 중복 없음 → UNION ALL 가능

-- 변환 불가: 중복 가능성 있음
SELECT customer_id FROM orders WHERE date = '2024-01-01'
UNION
SELECT customer_id FROM orders WHERE amount > 1000;
-- 동일 고객이 양쪽 조건 충족 가능 → UNION 유지
```

---

### 최적화 우선순위 매트릭스

#### Tier 1: 즉시 적용 (Low Risk, 극적 효과) ✅
1. **DEPENDENT SUBQUERY → JOIN** (10~100배 개선, 최우선)
2. **STRAIGHT_JOIN으로 조인 순서 최적화** (옵티마이저 오판 교정)
3. WHERE 절 함수 제거 (DATE, YEAR, MONTH 등 → 범위 조건)
4. OR → IN 변환
5. 불필요한 ORDER BY 제거 (집계 쿼리에서)
6. COUNT(column) → COUNT(*)
7. SELECT * → 명시적 컬럼
8. EXISTS 내부 SELECT 1
9. 상수 조건 단순화 (WHERE 1=1 제거)

#### Tier 2: 검증 후 적용 (Medium Risk)
- NOT IN → NOT EXISTS (NULL 안전성)
- LEFT → INNER JOIN (NULL 행 손실 검증 필수)
- HAVING → WHERE 이동 (비집계 조건만)
- 독립 서브쿼리 → JOIN
- OR → UNION ALL (index_merge 불가 시)
- IFNULL/COALESCE 조건 변환

#### Tier 3: 장기 과제 (High Risk / 스키마 변경)
- FIND_IN_SET → 정규화 (테이블 구조 변경 필요)
- LIKE '%...%' → FULLTEXT 인덱스
- UNION → UNION ALL (중복 검증 필수)
- DISTINCT 제거 (중복 없음 증명 필요)
- 불필요한 JOIN 제거 (비즈니스 로직 확인 필요)

#### 우선순위 판단 기준

| 지표 | Tier 1 | Tier 2 | Tier 3 |
|------|--------|--------|--------|
| 성능 개선 | 10배+ | 2~10배 | 상황별 |
| 결과 변경 위험 | 없음 | 검증 필요 | 높음 |
| 롤백 용이성 | 즉시 | 쉬움 | 어려움 |
| 스키마 변경 | 불필요 | 불필요 | 필요할 수 있음 |

## 3단계 검증 (핵심)

**중요: 결과값 변경 절대 금지! 모든 최적화는 3단계 검증을 통과해야 함**

### 1단계: 건수 검증

```sql
-- 원본
SELECT COUNT(*) FROM (원본쿼리) t1;
-- 최적화
SELECT COUNT(*) FROM (최적화쿼리) t2;
```
- 건수가 다르면 **즉시 실패**, 해당 쿼리 수정 안 함

### 2단계: 체크섬 검증

```sql
-- 모든 컬럼을 CONCAT하여 MD5 해시 비교
SELECT MD5(GROUP_CONCAT(
    CONCAT_WS('|', col1, col2, col3, ...)
    ORDER BY col1, col2
)) AS checksum
FROM (원본쿼리) t;
```
- 순서 보장을 위해 ORDER BY 포함
- 해시값 불일치 시 실패

### 3단계: 샘플 데이터 직접 비교

```python
import pandas as pd

# 원본 결과
df_original = pd.read_csv(StringIO(original_result), sep='\t')
# 최적화 결과
df_optimized = pd.read_csv(StringIO(optimized_result), sep='\t')

# 정렬 후 비교
df_original_sorted = df_original.sort_values(by=list(df_original.columns)).reset_index(drop=True)
df_optimized_sorted = df_optimized.sort_values(by=list(df_optimized.columns)).reset_index(drop=True)

if df_original_sorted.equals(df_optimized_sorted):
    print("검증 통과!")
else:
    print("검증 실패 - 결과가 다름")
```

### 추가 검증 (기법별)

#### ORDER BY 관련 검증
```sql
-- ORDER BY 제거 시: 순서 보존이 필요한지 확인
-- 상위 쿼리에서 ORDER BY 사용하거나 LIMIT 있으면 순서 중요

-- 검증: LIMIT과 함께 사용되는지 확인
SELECT * FROM (...) ORDER BY col LIMIT 10;  -- ORDER BY 제거 불가
SELECT COUNT(*) FROM (...) ORDER BY col;     -- ORDER BY 제거 가능
```

#### UNION → UNION ALL 검증
```sql
-- 중복 없음 확인
SELECT
    (SELECT COUNT(*) FROM (원본 UNION 쿼리)) as with_distinct,
    (SELECT COUNT(*) FROM (원본 UNION ALL 쿼리)) as without_distinct;

-- with_distinct = without_distinct 이면 변환 안전
```

#### LEFT → INNER JOIN 검증
```sql
-- NULL 행 손실 없음 확인
SELECT COUNT(*) FROM (원본 LEFT JOIN 쿼리) WHERE right_table.pk IS NULL;

-- 결과가 0이면 LEFT → INNER 변환 안전
-- 결과가 > 0이면 변환 불가 (NULL 행 존재)
```

#### DISTINCT 제거 검증
```sql
-- 중복 없음 확인
SELECT
    COUNT(*) as with_distinct,
    COUNT(*) OVER() as without_distinct  -- 또는 별도 쿼리
FROM (원본쿼리);

-- 동일하면 DISTINCT 제거 안전
```

## 검증 실패 시 처리

1. **즉시 중단** - 해당 쿼리 수정 안 함
2. **상세 리포트 출력**:
   - 어느 단계에서 실패했는지
   - 원본/최적화 건수 차이
   - 불일치 샘플 데이터 (있으면)
3. **수동 검토 요청** - 사용자가 직접 판단

## 안전 장치

### 드라이런 모드
```bash
# 분석만 수행, 수정 없음
# --dry-run 옵션 사용
```

### 백업 필수
```python
from datetime import datetime
import shutil

# 수정 전 백업 생성
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
backup_path = f"backups/queries.yaml.backup.{timestamp}"
shutil.copy("queries.yaml", backup_path)
print(f"백업 생성: {backup_path}")
```

### 하나씩 처리
- 한 쿼리 검증/수정 완료 후 다음 쿼리 진행
- 중간에 실패해도 이전 수정 사항은 유지

## 제약 조건

1. **결과값 변경 금지** - 3단계 검증 필수
2. **인덱스 추가 불가** - 쿼리 레벨 최적화만
3. **SELECT 문만 대상** - INSERT/UPDATE/DELETE 제외

## 실행 예시

```
# 출력 예시:
분석 중... (17개 쿼리)

[1/17] 상품 기준 바우처 조회
  EXPLAIN 결과:
    type: ref (✅ Good)
    rows: 1,523
    filtered: 11.2%
    key: idx_product
    Extra: Using index (✅ Excellent - 커버링 인덱스)
  상태: ✅ 양호

[2/17] MSP 통화 설정 조회
  EXPLAIN 결과:
    type: ALL (Critical - Full Table Scan)
    rows: 45,000
    filtered: 100% (Warning - 필터링 없음)
    key: NULL (Critical - 인덱스 미사용)
    Extra: Using filesort (Warning)

  발견된 패턴:
    - 인덱스 컬럼 함수 사용: DATE(created_at) = '...'
    - OR 조건 다수: status = 'A' OR status = 'B' OR status = 'C'

  최적화 제안 (Tier 1 - Low Risk):
    1. DATE(created_at) → 범위 조건으로 변환
    2. OR → IN 변환

  검증 중...
    1단계 (건수): 원본 234건, 최적화 234건 ✓
    2단계 (체크섬): 일치 ✓
    3단계 (샘플): 일치 ✓

  queries.yaml 업데이트 완료!
  개선: rows 45,000 → 2,300 (94.8% 감소)

...

=== 요약 ===
분석: 17개

경고 수준별 분포:
  Critical: 2개
  Warning: 5개
  Info: 3개
  Good/Excellent: 7개

최적화 결과:
  ✅ 완료: 3개
  ⚠️ 실패 (검증 불통): 2개
  ℹ️ 수동 검토 필요: 1개
  - 양호: 11개
```

## 출력 형식 (필수)

### 기본 구조
```
[Query #N] 쿼리 설명

EXPLAIN 전체 결과:
┌────┬─────────────┬───────┬──────┬────────┬─────────┬──────────────┐
│ id │ select_type │ table │ type │  rows  │   key   │    Extra     │
├────┼─────────────┼───────┼──────┼────────┼─────────┼──────────────┤
│ 1  │ SIMPLE      │ t1    │ ALL  │ 32,325 │ NULL    │ Using where  │
│ 1  │ SIMPLE      │ t2    │ ref  │ 6      │ idx_col │ Using index  │
└────┴─────────────┴───────┴──────┴────────┴─────────┴──────────────┘

분석:
   ✅ select_type: 모두 SIMPLE (DEPENDENT SUBQUERY 없음)
   Critical: t1 테이블 ALL (32,325행 풀스캔)
   Warning: Using where

쿼리 패턴:
   FIND_IN_SET(col, csv_col) - Tier 3, 정규화 필요
   IFNULL(계산식, 0) >= 18 - Tier 2, NULL 체크 분리

최적화 제안 (Tier 1):

-- Before (현재)
SELECT good_idx, order_info_type_idx, type_title
FROM good_base
INNER JOIN good_order_info_types ON good_base.order_info_type_idx = good_order_info_types.type_idx
WHERE chk_open = 'Y' AND chk_sel = 'Y';

-- After (STRAIGHT_JOIN)
SELECT good_idx, order_info_type_idx, goit.type_title
FROM good_base gb
STRAIGHT_JOIN good_order_info_types goit ON gb.order_info_type_idx = goit.type_idx
WHERE gb.chk_open = 'Y' AND gb.chk_sel = 'Y';

⚠️ 결과 검증 필수:
-- 반드시 Before와 After의 결과가 동일한지 확인할 것!
SELECT COUNT(*) FROM (Before쿼리) t1;
SELECT COUNT(*) FROM (After쿼리) t2;
-- 두 결과가 완전히 일치해야 함!

예상 효과:
- 드라이빙: good_order_info_types (ALL 1,518행) → good_base (필터 후)
- 조인 타입: rowid filter 제거
- 처리 행 감소: 약 10~100배

   Tier 3 (장기):
   - csv_col 정규화 테이블 필요
```

### 예상 효과 표시 템플릿

Tier 1 제안 시 반드시 아래 형식으로 예상 효과 표시:

```
예상 효과:
- 드라이빙 테이블: {before_table} ({before_type} {before_rows}행) → {after_table}
- 조인 타입 변화: {before_join_type} → {after_join_type}
- 처리 행 감소: 약 {N}배 (또는 {before_rows} → {after_rows}행)
- rowid filter: 제거 (해당 시)
```

### DEPENDENT SUBQUERY 발견 시 출력 예시
```
[Query #X] 설명

EXPLAIN 전체 결과:
┌────┬────────────────────┬───────┬──────┬────────┐
│ id │   select_type      │ table │ type │  rows  │
├────┼────────────────────┼───────┼──────┼────────┤
│ 1  │ PRIMARY            │ t1    │ ALL  │ 10,000 │
│ 2  │ DEPENDENT SUBQUERY │ t2    │ ref  │ 500    │  ← Critical
└────┴────────────────────┴───────┴──────┴────────┘

Critical: DEPENDENT SUBQUERY 감지!
   예상 실행: 10,000 × 500 = 5,000,000회

최적화 (Tier 1, 최우선):
   -- Before
   WHERE col IN (SELECT ... FROM t2 WHERE ...)

   -- After
   INNER JOIN t2 ON ...
   WHERE ...

   예상 효과: 500만 번 → 1번 실행 (수천 배 향상)
```

### 복잡한 쿼리 분석 예시
```
[Query #3] 투어 카테고리 마진율 조회

EXPLAIN 전체 (5행):
  id=1, SIMPLE, gb, ALL, 32,325, Using where; Using temporary
  id=1, SIMPLE, go, ref, 6, Using index condition
  id=1, SIMPLE, goi, ref, 1, Using where
  id=1, SIMPLE, t, ref, 224, Using index
  id=1, SIMPLE, tt, ref, 1, Using index

EXPLAIN 분석:
  ✅ select_type: 모두 SIMPLE (DEPENDENT SUBQUERY 없음)
  Critical: 드라이빙 gb (ALL, 32,325행 풀스캔)
  Warning: Using temporary

쿼리 패턴 분석:
  FIND_IN_SET(tax.idx, gb.good_cat_idx) > 0 - 인덱스 미사용 (Tier 3)
  IFNULL(((goi.price - goi.price_supply) / goi.price * 100), 0) >= 18 - 계산식

최적화 제안:
  Tier 1: IFNULL 제거 → goi.price IS NOT NULL AND ... >= 18
  Tier 3: FIND_IN_SET → good_cat_idx 정규화 필요 (장기 과제)
```

### 요약 테이블 (전체 분석 완료 후)

| 쿼리 | type | rows | filtered | key | Extra | 상태 |
|------|------|------|----------|-----|-------|------|
| 상품 조회 | ref | 1,523 | 11.2% | idx_prod | Using index | ✅ 양호 |
| 통화 설정 조회 | ALL | 45,000 | 100% | NULL | filesort | Critical |
| 투어 조회 | index | 8,200 | 45% | PRIMARY | Using where | Warning |

### 최적화 결과 요약

```
[✅ 최적화 완료] (3건)
┌─────────────────────┬────────────────────────────┬──────────────────┐
│ 쿼리                │ 적용된 기법                │ 개선 효과        │
├─────────────────────┼────────────────────────────┼──────────────────┤
│ 통화 설정 조회      │ Tier1: OR → IN             │ rows: 45k → 2.3k │
│ 예약 현황           │ Tier1: 인덱스 함수 제거    │ type: ALL → ref  │
│ 회원 통계           │ Tier2: 서브쿼리 → JOIN     │ rows: 12k → 800  │
└─────────────────────┴────────────────────────────┴──────────────────┘

[⚠️ 최적화 실패 - 검증 불통] (2건)
┌─────────────────────┬────────────────────────────┬──────────────────┐
│ 쿼리                │ 시도한 기법                │ 실패 원인        │
├─────────────────────┼────────────────────────────┼──────────────────┤
│ 카테고리 조회       │ Tier2: LEFT → INNER JOIN   │ 2단계 체크섬 불일치 │
│ 결제 내역 조회      │ Tier3: DISTINCT 제거       │ 1단계 건수 불일치   │
└─────────────────────┴────────────────────────────┴──────────────────┘

[ℹ️ 수동 검토 필요] (1건)
┌─────────────────────┬────────────────────────────┬──────────────────┐
│ 쿼리                │ 발견된 패턴                │ 권장 조치        │
├─────────────────────┼────────────────────────────┼──────────────────┤
│ 결제 정보 조회      │ 중첩 서브쿼리 3단계        │ 쿼리 재설계 필요 │
└─────────────────────┴────────────────────────────┴──────────────────┘
```

## 분석 체크리스트

모든 쿼리 분석 완료 전 이 체크리스트를 확인하세요.

### 1. EXPLAIN 분석 완료

┌─────────────────────────────┬────────┬──────────────────┐
│           항목              │  결과  │       발견       │
├─────────────────────────────┼────────┼──────────────────┤
│ 모든 행 출력                │   ✓    │ 전체 EXPLAIN 출력│
├─────────────────────────────┼────────┼──────────────────┤
│ DEPENDENT SUBQUERY 확인     │   ✓    │ 0건 발견         │
├─────────────────────────────┼────────┼──────────────────┤
│ DEPENDENT UNION 확인        │   ✓    │ 0건 발견         │
├─────────────────────────────┼────────┼──────────────────┤
│ UNCACHEABLE SUBQUERY 확인   │   ✓    │ 0건 발견         │
├─────────────────────────────┼────────┼──────────────────┤
│ type: ALL/index             │   ✓    │ N건 (#...)       │
├─────────────────────────────┼────────┼──────────────────┤
│ rows × 실행횟수 계산        │  N/A   │ DEPENDENT 없음   │
├─────────────────────────────┼────────┼──────────────────┤
│ Using temporary             │   ✓    │ N건 (#...)       │
├─────────────────────────────┼────────┼──────────────────┤
│ Using filesort              │   ✓    │ N건 (#...)       │
└─────────────────────────────┴────────┴──────────────────┘

### 2. 쿼리 패턴 분석 완료

┌──────────────────────┬────────┬─────────────────┐
│        패턴          │  결과  │      발견       │
├──────────────────────┼────────┼─────────────────┤
│ WHERE DATE()         │   ✓    │ N건 (#...)      │
├──────────────────────┼────────┼─────────────────┤
│ WHERE IFNULL()       │   ✓    │ N건 (#...)      │
├──────────────────────┼────────┼─────────────────┤
│ FIND_IN_SET()        │   ✓    │ N건 (#...)      │
├──────────────────────┼────────┼─────────────────┤
│ LIKE '%...%'         │   ✓    │ N건 (#...)      │
├──────────────────────┼────────┼─────────────────┤
│ GROUP BY DATE()      │   ✓    │ N건 (#...)      │
└──────────────────────┴────────┴─────────────────┘

### 3. 최적화 우선순위 적용

┌────┬──────────────────────────┬────────┬─────────────────┐
│ #  │          항목            │  결과  │      발견       │
├────┼──────────────────────────┼────────┼─────────────────┤
│ 1  │ DEPENDENT SUBQUERY       │  N/A   │ 발견 안 됨      │
├────┼──────────────────────────┼────────┼─────────────────┤
│ 2  │ Full Table Scan + 조인   │   ✓    │ N건, 제안 포함  │
├────┼──────────────────────────┼────────┼─────────────────┤
│ 3  │ WHERE 함수 사용          │   ✓    │ N건, 제안 포함  │
├────┼──────────────────────────┼────────┼─────────────────┤
│ 4  │ FIND_IN_SET/LIKE         │   ✓    │ N건, Tier 3     │
└────┴──────────────────────────┴────────┴─────────────────┘

### 4. 출력 품질 확인

┌──────────────────────────────────────────┬────────┐
│                  항목                    │  결과  │
├──────────────────────────────────────────┼────────┤
│ EXPLAIN 전체가 테이블 형식으로 출력됨    │   ✓    │
├──────────────────────────────────────────┼────────┤
│ select_type이 명확히 표시됨              │   ✓    │
├──────────────────────────────────────────┼────────┤
│ 쿼리 패턴이 Tier와 함께 표시됨           │   ✓    │
├──────────────────────────────────────────┼────────┤
│ 최적화 제안이 Before/After 코드 포함     │   ✓    │
├──────────────────────────────────────────┼────────┤
│ 예상 효과가 수치로 제시됨                │   ✓    │
├──────────────────────────────────────────┼────────┤
│ 결과 검증 필수 경고 포함                 │   ✓    │
└──────────────────────────────────────────┴────────┘

## 참조

- [MySQL EXPLAIN 공식 문서](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [MariaDB EXPLAIN 공식 문서](https://mariadb.com/kb/en/explain/)
- [MySQL 옵티마이저 힌트](https://dev.mysql.com/doc/refman/8.0/en/optimizer-hints.html)
