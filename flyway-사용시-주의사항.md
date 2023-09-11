# Command-line - clean
구성된 스키마의 모든 객체(테이블, 뷰, 프로시저, 트리거 등)를 삭제합니다. 
Flyway 버전 7.0 이후에는 'cleandisabled' 옵션이 기본적으로 'false'로 설정되어 있습니다. 
따라서 'clean' 기능을 사용하려면 'cleandisabled' 옵션을 'true'로 변경해야 합니다.

# ❗ 기존에 마이그레이션된 sql 파일을 수정할 경우 `ValidateException` 이 발생한다.
```
Caused by: org.flywaydb.core.api.exception.FlywayValidateException: Validate failed: Migrations have failed validation
Migration checksum mismatch for migration version 4
-> Applied to database : 1319154548
-> Resolved locally    : -1663814440
Either revert the changes to the migration, or run repair to update the schema history.
```
기존에 존재하고 있던, 버전 관리에 반영된 Script 파일은 절대 수정하거나 삭제해서는 안된다. 새로운 변경사항이 발생하면 새롭게 Script 파일을 만들어서 추가해주어야 한다.

# defer-datasource-initialization: true
Hibernate 초기화 이전에 sql 스크립트를 실행할지를 설정
flyway와 함께 사용할 경우 충돌이 발생한다.
![image](https://github.com/woowacourse-teams/2023-diggin-room/assets/83541246/df358c13-e6ec-4472-834a-e87fbb749c8a)
https://docs.spring.io/spring-boot/docs/2.5.2/reference/htmlsingle/#howto.data-initialization.using-basic-sql-scripts

# flyway -> validate 순서로 실행
spring.jpa.hibernate.ddl-auto = validate 
spring.flyway.enabled = true

# flyway_schema_history 가 없으면 flywayValidate 불가능
flyway clean validate 주의


