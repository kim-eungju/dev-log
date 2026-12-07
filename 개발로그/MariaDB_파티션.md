# MariaDB 날짜 파티션으로 오래된 데이터와 디스크 공간 정리하기

`result_code_list`에 약 3천만 행이 있고, 여러 번 삭제했는데도 InnoDB의 `.ibd` 파일이 약 150GB였다. 날짜별로 데이터를 통째로 삭제할 수 있다면 `RANGE` 파티션을 이용해 삭제한 만큼 디스크 공간을 OS에 돌려줄 수 있다.

## DELETE와 DROP PARTITION

| 명령 | 동작 | OS에 디스크 공간 반환 |
| --- | --- | --- |
| `DELETE ... WHERE ...` | 조건에 맞는 행을 삭제한다. `JOIN`으로 다른 테이블의 날짜를 참조할 수 있다. | 파일 크기는 보통 그대로다. InnoDB가 내부의 빈 공간을 재사용할 수 있다. |
| `ALTER TABLE ... DROP PARTITION ...` | 지정한 파티션 전체와 그 안의 모든 행을 제거한다. | 파티션별로 독립된 `.ibd`를 쓰면 명령 완료 시 해당 파일의 공간이 반환된다. |

InnoDB에서 파티션을 만들 때 `innodb_file_per_table=ON`이면 파티션별 `.ibd`가 생긴다. 월별 파티션은 한 달치를 통째로 삭제할 때 맞고, 하루 단위로 삭제해야 한다면 일별 파티션이 맞다. 보존할 행이 같은 파티션에 있다면 그 파티션을 삭제할 수 없다.

## 스캔 날짜가 부모 테이블에 있을 때

```text
inspection_scan 1 : N inspection_result 1 : N result_code_list
```

스캔 시각은 `inspection_scan`에 있다. `result_code_list`를 스캔 날짜 기준으로 나누려면, 예를 들어 `scan_date DATE NOT NULL`을 두고 **같은 스캔의 날짜를 코드 행에 저장**한다.

- **기존 행**은 두 관계를 조인해서 원본 스캔 날짜를 가져온다. 옮기기 전에 스캔에 연결되지 않거나 날짜가 비어 있는 행도 확인한다.
- **새 행**은 저장할 때 같은 규칙으로 스캔 날짜를 함께 기록한다. 스캔 시각에 시간대가 적용된다면 월 경계를 계산할 기준 시간대를 통일한다.
- 일반 InnoDB 행에는 생성 시각이 자동으로 기록되지 않는다. 지금 `DEFAULT CURRENT_TIMESTAMP`로 컬럼을 추가하면 기존 행에 들어가는 기본값은 스키마 변경 시점의 시각이다. 과거 행의 날짜는 `inspection_scan`처럼 기록이 남아 있는 곳에서 가져온다.

`JOIN`은 날짜를 옮겨 담거나 `DELETE`로 개별 행을 고를 때 쓴다. `DROP PARTITION`을 실행할 때 MariaDB에 전달하는 것은 파티션 이름이다.

## 날짜를 어느 파티션에 넣을지 선언하기

아래는 `CREATE TABLE`의 컬럼·키 정의와 `ENGINE=InnoDB` 뒤에 붙이는 예시다. 기존 테이블에도 필요한 컬럼과 키를 준비한 후 `ALTER TABLE`로 파티셔닝을 적용할 수 있다.

```sql
PARTITION BY RANGE COLUMNS (scan_date) (
    PARTITION p_before_sep VALUES LESS THAN ('2026-09-01'),
    PARTITION p202609      VALUES LESS THAN ('2026-10-01'),
    PARTITION p202610      VALUES LESS THAN ('2026-11-01')
)
```

`VALUES LESS THAN`은 상한을 포함하지 않는다. 이 정의에서 `2026-09-15`는 `p202609`로, `2026-10-01`은 `p202610`으로 들어간다. 파티션 이름은 사람이 붙이는 이름이고 실제 범위는 경계값으로 결정된다. 가장 오래된 파티션을 제거하면 남아 있는 첫 파티션의 범위가 과거 쪽으로 넓어지므로, 이미 폐기한 기간의 데이터가 늦게 들어올 수 있다면 입력 정책도 정해야 한다.

이 예시는 `MAXVALUE` 파티션이 없으므로 11월 데이터가 들어오기 전에 다음 파티션을 추가한다.

```sql
ALTER TABLE result_code_list
ADD PARTITION (
    PARTITION p202611 VALUES LESS THAN ('2026-12-01')
);
```

## Spring 스케줄러로 파티션 삭제하기

`@Scheduled` 작업에서 삭제 시점과 대상을 결정하고, `JdbcTemplate`으로 DDL을 실행한다. 아래 코드는 **9월 파티션 전체를 지워도 되는 시점**의 예시다.

```java
jdbcTemplate.execute("""
    ALTER TABLE result_code_list
    DROP PARTITION IF EXISTS p202609
    """);
```

- 실행 전 `INFORMATION_SCHEMA.PARTITIONS`에서 대상 파티션의 실제 범위를 확인한다. `IF EXISTS`는 대상이 이미 없을 때 재실행하기 위한 옵션이다.
- `ALTER TABLE`은 암묵적으로 커밋되므로 업무 트랜잭션과 분리한다. Spring에서 롤백해도 삭제된 파티션은 복구되지 않는다.
- 메타데이터 락 때문에 다른 트랜잭션이 끝날 때까지 기다릴 수 있다. 스케줄러가 여러 인스턴스에서 중복 실행되지 않도록 구성하고, 실행 계정의 DDL 권한도 확인한다.

## 기존 150GB 테이블에서 확인할 것

1. **외래 키** — MariaDB 파티션 테이블은 FK를 갖거나 다른 테이블의 FK로 참조될 수 없다. 앱의 1:N 관계에 실제 DB FK가 걸려 있는지 양방향으로 확인한다.
2. **기본 키와 유니크 키** — 파티션에 쓰는 `scan_date`는 PK를 포함한 모든 유니크 키의 일부여야 한다. `PRIMARY KEY (id)`를 `PRIMARY KEY (id, scan_date)`로 바꾸면 DB가 보장하는 유일성은 `id` 단독이 아니라 두 값의 조합이다.
3. **전환 중 여유 공간과 잠금** — 기존 데이터를 날짜별로 다시 쓸 때는 원본 파일과 새 데이터·인덱스, 작업용 임시 공간을 함께 고려한다. 새 크기는 남은 데이터와 인덱스에 따라 달라진다. MariaDB 버전과 운영 쓰기 부하에 맞춰 전환 시간과 잠금 영향도 확인한다.

```sql
SELECT VERSION(), @@GLOBAL.innodb_file_per_table;
SHOW CREATE TABLE result_code_list;
```

## 쉽게 기억하기

**넣을 때** 스캔 날짜를 보고 9월 상자에 담는다. **버릴 때** 9월 상자를 통째로 버린다. 상자가 독립된 `.ibd` 파일이면 안의 행과 함께 파일이 차지하던 디스크 자리도 비워진다.

## 참고 문서

- [MariaDB · RANGE Partitioning](https://mariadb.com/docs/server/server-usage/partitioning-tables/partitioning-types/range-partitioning-type)
- [MariaDB · Partitioning Overview](https://mariadb.com/docs/server/server-usage/partitioning-tables/partitioning-overview)
- [MariaDB · Partitions Files](https://mariadb.com/docs/server/server-usage/partitioning-tables/partitions-files)
- [MariaDB · Partitioning Limitations](https://mariadb.com/docs/server/server-usage/partitioning-tables/partitioning-limitations)
- [MariaDB · ALTER TABLE](https://mariadb.com/docs/server/reference/sql-statements/data-definition/alter/alter-table)
- [MariaDB · Implicit Commit](https://mariadb.com/docs/server/reference/sql-statements/transactions/sql-statements-that-cause-an-implicit-commit)
- [MariaDB · Instant ADD COLUMN for InnoDB](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-online-ddl/instant-add-column-for-innodb)
