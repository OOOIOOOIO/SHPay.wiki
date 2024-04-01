```
server:
  servlet:
    session:
      cookie:
        name: JSESSIONID
spring:
  config:
    activate:
      on-profile: local
  web:
    resources:
      add-mappings: false
  data:
    redis:
      host: -
      port: 6379 
  session:
    store-type: redis



  datasource:
    url: jdbc:mysql://localhost:3306/{-}?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC&characterEncoding=UTF-8
    username: -
    password: -
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    open-in-view: false
    database: mysql
    show-sql: true
    hibernate:
      ddl-auto: none
    properties:
      hibernate:
        format_sql: true
        default_batch_fetch_size: 500
    database-platform: org.hibernate.dialect.MySQL8Dialect



openbanking:
  bank-tran-id: -
  client-id: -
  client-secret: -
  redirect-uri: -




```