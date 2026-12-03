# MariaDB(InnoDB) 데이터 삭제 후 테이블 용량과 공간 재사용

> 계기: 점검내역 삭제 후 `result_code_list` 테이블 용량을 보다가 정리함

## 한 줄 요약

데이터를 삭제하면 **DB 파일 크기는 그대로**지만, 그 안에 **빈 공간이 생겨서 다음에 들어오는 데이터가 그 자리를 다시 씁니다.**

---

## 1. 용량을 보는 두 가지 숫자

| 구분 | 확인 방법 | 의미 |
|---|---|---|
| **파일 크기** | `ls -lh /var/lib/mysql/<DB>/<테이블>.ibd` | 디스크에서 실제로 차지하는 크기 (테이블스페이스) |
| **사용 중인 크기** | `information_schema.TABLES`의 `data_length` + `index_length` | 파일 안에서 데이터가 실제로 들어 있는 크기 |

> `.ibd` = InnoDB Data file. `innodb_file_per_table=ON`이면 테이블마다 하나씩 생기는 데이터 파일.

파일 안은 이렇게 나뉩니다.

```
.ibd 파일 크기  ≈  data_length  +  index_length  +  data_free
                   (데이터)        (인덱스)         (빈 공간)
```

`data_length`는 행 바이트 합계가 아니라 **사용 중인 페이지(16KB) 수 × 16KB** 라서 실제 행 데이터보다 조금 크게 나옵니다.

---

## 2. 예시 (`result_code_list`, 약 30만 건)

```
data_mb  = 315   ← 데이터가 실제로 쓰는 공간
index_mb =  69   ← 인덱스가 실제로 쓰는 공간
free_mb  = 617   ← 비어 있는 공간 (재사용 대기)
-----------------
합계     ≈ 1,001MB

.ibd 파일 = 1,020MB  (나머지 약 19MB는 테이블스페이스 관리용 페이지)
```

- 테이블 파일은 이미 **약 1GB까지 늘어나 있음**
- 그중 실제로 쓰는 건 **약 384MB**
- **617MB는 비어 있어서** 새 데이터가 여기부터 채움

---

## 3. 삭제하면 무슨 일이 생기나

```
[삭제 전]  ██████████████████████████  사용 중 929MB  → 파일 1GB
[삭제 후]  █████████░░░░░░░░░░░░░░░░░  사용 중 315MB + 빈 공간 617MB  → 파일 1GB (그대로)
[새 INSERT] ██████████████░░░░░░░░░░░░  빈 공간부터 채움  → 파일 1GB (그대로)
```

- 삭제해도 **파일 크기(디스크 용량)는 줄지 않음**
- 대신 빈 공간이 생겨서, 그만큼은 **파일이 더 커지지 않고** 새 데이터를 받음
- 빈 공간을 다 쓰면 그때부터 파일이 다시 커짐

### 재사용이 잘 되는 경우 / 안 되는 경우

- **잘 됨**: 함께 INSERT된 행 묶음(PK가 연속)을 통째로 지울 때 → 페이지가 통째로 비어 재사용됨
- **잘 안 됨**: 여기저기 조금씩 지울 때 → 반쯤 빈 페이지가 남는데, auto-increment PK는 맨 뒤에만 붙으므로 그 자리를 잘 못 씀
- LONGTEXT 같은 큰 값은 별도 페이지(overflow)에 저장되며, 이것도 함께 비워지고 재사용됨
- `innodb_file_per_table=OFF`면 공용 `ibdata1`에 들어가서 다른 테이블과 공유됨 (재사용은 되지만 파일을 줄일 방법이 사실상 없음)

---

## 4. 삭제 후 숫자는 언제 바뀌나

삭제 후에는 **두 단계**가 따로 진행됩니다.

### ① 실제 공간 정리 (purge) — 보통 수 초~수 분

- DELETE를 커밋해도 행은 바로 사라지지 않고 "삭제됨" 표시만 해 둠
- 백그라운드 **purge 스레드**가 실제로 지우고 페이지를 비움
- 오래 열린 트랜잭션이 있으면 그만큼 늦어짐
- **재사용은 이 단계만 끝나면 바로 가능**

```sql
SHOW ENGINE INNODB STATUS\G
-- TRANSACTIONS 부분 "History list length"가 0에 가까우면 purge 완료
```

### ② 통계 갱신 (`data_length`) — 조건이 될 때까지 대기

`data_length`는 **통계값**이라 아래 조건일 때만 바뀝니다. 그 전에는 몇 번을 조회해도 같은 숫자가 나옵니다.

| # | 조건 | 설명 |
|---|---|---|
| 1 | **행 변경이 10% 초과** | 마지막 계산 이후 INSERT/UPDATE/DELETE 된 행이 전체의 10%를 넘으면 백그라운드에서 자동 갱신 (`innodb_stats_auto_recalc=ON`) |
| 2 | **`ANALYZE TABLE` 실행** | 수동으로 즉시 갱신 (데이터는 바뀌지 않음, 금방 끝남) |
| 3 | **테이블 재구성** | `OPTIMIZE TABLE`, 테이블을 다시 만드는 `ALTER TABLE` |

- **서버 재시작으로는 갱신 안 됨**: 통계가 `mysql.innodb_table_stats`에 저장돼 있어 그대로 다시 읽음
- **조회만 해서는 갱신 안 됨**
- 예) 30만 건 테이블이면 약 3만 건이 바뀌어야 자동 갱신

> 숫자가 안 바뀌는 건 "계산이 오래 걸려서"가 아니라 **"아직 계산할 조건이 안 돼서"** 입니다.

### `data_free`는 조금 다름

- 조회할 때마다 테이블스페이스를 보고 계산 → purge가 끝나면 비교적 바로 늘어남
- 단, **통째로 빈 1MB 단위(extent)** 만 셈 → 실제 빈 공간보다 적게 보일 수 있음
- 그래서 삭제 직후에는 `data_length`(옛날 값)와 `data_free`(새 값)에 같은 공간이 **이중으로 잡혀** 합계가 파일 크기보다 크게 나올 수 있음

### 통계 설정 확인

```sql
SHOW VARIABLES LIKE 'innodb_stats_persistent';   -- ON(기본값)이면 위 표대로 동작
SHOW VARIABLES LIKE 'innodb_stats_auto_recalc';  -- ON이면 10% 자동 갱신

SELECT last_update, n_rows
FROM mysql.innodb_table_stats
WHERE database_name = '<DB>' AND table_name = '<테이블>';  -- 마지막 갱신 시각
```

> `innodb_stats_persistent=OFF`면 규칙이 다름: 테이블을 처음 열 때, 또는 행이 1/16 넘게 바뀌었을 때 갱신

---

## 5. 자주 헷갈리는 점

**Q. 조회할 때 929MB였다가 갑자기 315MB가 됐다.**
`data_length`는 실시간 값이 아니라 **통계값**. 통계가 다시 계산될 때 한꺼번에 반영된 것이지, 그 순간 줄어든 게 아님. (4번 참고)

**Q. 행 수는 늘었는데 용량 숫자가 그대로다.**
같은 이유. 통계 갱신 조건이 안 됐을 뿐.

**Q. 디스크 용량을 실제로 줄이고 싶다.**
`OPTIMIZE TABLE <테이블>;`을 실행하면 파일이 줄어듦. 다만,
- 테이블을 새로 만드는 작업이라 **시간이 오래 걸리고**
- 작업 중 **테이블 크기만큼 디스크 여유 공간이 필요**

디스크가 부족한 상황이 아니면 **그대로 두는 게 낫다.** 어차피 다시 채워질 공간.

---

## 6. 확인용 명령어

```sql
-- 통계를 지금 기준으로 갱신 (선택)
ANALYZE TABLE <DB>.<테이블>;

SELECT ROUND(data_length/1024/1024)  AS data_mb,
       ROUND(index_length/1024/1024) AS index_mb,
       ROUND(data_free/1024/1024)    AS free_mb
FROM information_schema.TABLES
WHERE table_schema = '<DB>' AND table_name = '<테이블>';

SHOW VARIABLES LIKE 'innodb_file_per_table';
```

```bash
sudo ls -lh /var/lib/mysql/<DB>/<테이블>.ibd
```
