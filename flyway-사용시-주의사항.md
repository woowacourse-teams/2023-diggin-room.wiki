# 프로덕션 환경에선 Flyway를 활성화 시킨 이유
현업에서는 데이터건수와 데이터베이스에 따라서 단순한 컬럼 추가라도 수십분씩 걸릴 수 있습니다. 
이러한 작업은 서비스에 영향을 주게 됩니다.

하지만 저희 서비스는 아직 규모가 작아서 해당 사항이 없고,
dev에서 충분한 테스트를 거친후에 prod에 반영되기때문에 잘못 작성된 script가 prod 까지 반영될 가능성이 매우 적기 때문에
개발 편의성을 위해서 Flyway를 활성화 하였습니다.

# ❗ 기존에 마이그레이션된 sql 파일을 수정할 경우 `ValidateException` 이 발생한다.
```
Caused by: org.flywaydb.core.api.exception.FlywayValidateException: Validate failed: Migrations have failed validation
Migration checksum mismatch for migration version 4
-> Applied to database : 1319154548
-> Resolved locally    : -1663814440
Either revert the changes to the migration, or run repair to update the schema history.
```
기존에 존재하고 있던, 버전 관리에 반영된 Script 파일은 절대 수정하거나 삭제해서는 안된다. 새로운 변경사항이 발생하면 새롭게 Script 파일을 만들어서 추가해주어야 한다.

# ❗ defer-datasource-initialization: true
Hibernate 초기화 이전에 sql 스크립트를 실행할지를 설정
flyway와 함께 사용할 경우 충돌이 발생한다.
![image](https://github.com/woowacourse-teams/2023-diggin-room/assets/83541246/df358c13-e6ec-4472-834a-e87fbb749c8a)
[출처](https://docs.spring.io/spring-boot/docs/2.5.2/reference/htmlsingle/#howto.data-initialization.using-basic-sql-scripts)







# ❗ 새로 스크립트를 작성한다면, 스크립트의 버전을 이전보다 꼭 높게 적어야 한다.
예를 들어, 이전에 1.0였다면 이후에는 2.0과 같이 더 높은 숫자를 써야 한다. 
이전보다 낮은 숫자를 쓰면, Flyway가 이를 무시하고 적용하지 않는다.

# flyway -> validate 순서로 실행
spring.jpa.hibernate.ddl-auto = validate 
spring.flyway.enabled = true

# flyway_schema_history 가 없으면 flywayValidate 불가능
flyway clean validate 후 주의

# flyway9.21.1 기준으로 MySQL 8.1 을 지원하지 않는다.

# Command-line - clean
구성된 스키마의 모든 객체(테이블, 뷰, 프로시저, 트리거 등)를 삭제합니다. 
Flyway 버전 7.0 이후에는 'cleandisabled' 옵션이 기본적으로 'false'로 설정되어 있습니다. 
따라서 'clean' 기능을 사용하려면 'cleandisabled' 옵션을 'true'로 변경해야 합니다.


