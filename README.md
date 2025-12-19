CM SPRING BOOT CODEMAKER
------------------
The Spring Boot Codemaker Library is a reusable library that automatically generates Spring Boot source code based on:
`````
Database connection details
Existing database tables
Simple annotations
application.yml/properties configuration
`````
This library eliminates repetitive boilerplate coding by generating a complete CRUD-ready backend structure with minimal effort.

✨ What This Library Generates
-------------------------------
For each table in the connected database, the library generates:
🧱 Persistence Layer
`````
✅ Entity class (based on table structure)
✅ JpaRepository interface for each entity
`````
🧠 Service Layer
`````
✅ Base Service Interface (generic CRUD operations)
✅ Entity-specific Service Interface
✅ Service Implementation class
`````
🌐 Controller Layer
`````
✅ REST Controller for each entity
✅ Standard CRUD endpoints:
    GET
    POST
    PUT
    DELETE
`````
⚙️ Configuration
`````
✅ Common configuration classes
✅ Reusable utility components
`````
🏗️ Generated Project Structure
-------------------------------
This is the project structure generated using this library
`````
src/main/java
 └── <your.project.package>
     ├── config
     │   └── CommonConfiguration.java
     ├── controller
     │   └── SampleController.java
     ├── entity
     │   └── SampleEntity.java
     ├── repository
     │   └── SampleRepository.java ( interface )
     ├── service
     │   ├── BaseService.java
     │   ├── SampleService.java ( interface )
     │   └── impl
     │       └── SampleServiceImpl.java

`````   

🧩 How Code Generation Works
-----------------------------
1️⃣ The library reads database metadata

2️⃣ Identifies:
`````
   Tables
   Columns
   Primary keys
   Data types

`````
3️⃣ Maps database types → Java types

4️⃣ Generates:
`````
  JPA annotations
  Repository interface
  Service contracts
  Controllers
`````
5️⃣ Registers everything as Spring beans

🔌 How to Use the Library
---------------------------
Step 1: Add Dependency 

For Maven project
```
<dependency>
    <groupId>io.github.codemaker-89</groupId>
    <artifactId>cm-spring-codemaker</artifactId>
    <version>RELEASE</version>
</dependency>
```
For Gradle Project 
```
implementation("io.github.codemaker-89:cm-spring-codemaker:RELEASE")
````
Step 2: Scan all components of library and your project.

Use the following code in your main class. (Replace the default @SpringBootApplication annotation)
```
@SpringBootApplication(scanBasePackages = {"<your.project.package>","com.cm.codemaker"})
````

⚙️ Application Properties Configuration
----------------------------------------
The library is configurable via application.yml or application.properties in the consuming application.

YAML Code
 ````
# ===============================
# Server Configuration
# ===============================
server:
  port: <your-port-no>
  servlet:
    context-path: /<your_app_context_path_name>

# ===============================
# Spring Application Name
# ===============================
spring:
  application:
    name: <your_application_name>
# ===============================
# Datasource Configuration
# ===============================
  datasource:
    driver-class-name: <database-driver-class-name>
    url: <database-url>
    username: <database-username>
    password: <database-password>
# ===============================
# JPA / Hibernate Configuration
# ===============================
  jpa:
    hibernate:
      naming:
        physical-strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
    show-sql: true
    properties:
      hibernate:
        dialect: <database-dialect>
# ===============================
# Spring Configuration
# ===============================
  main:
    allow-bean-definition-overriding: true
    allow-circular-references: true
# ===============================
# Web / Error Configuration 
# ===============================						
  web:
    error:
      whitelabel:
        enabled: false

# ================================
# Custom CM Security Configuration
# ================================
#provide custom header for Context-Token and path that dont need token 
  jackson:
    time-zone: <your/timezone>
    date-format: <date:time:format>
      
cm:
  key: <enter_key_here>
  overwrite: false
  author: <your signature>
  timezone: <your/timezone>
````
Properties Code
`````
# ===============================
# Server Configuration
# ===============================
server.port=<your-port-no>
server.servlet.context-path=/<your_app_context_path_name>

# ===============================
# Spring Application Name
# ===============================
spring.application.name=<your_application_name>

# ===============================
# Datasource Configuration
# ===============================
spring.datasource.driver-class-name=<database-driver-class-name>
spring.datasource.url=<database-url>
spring.datasource.username=<database-username>
spring.datasource.password=<database-password>

# ===============================
# JPA / Hibernate Configuration
# ===============================
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=<database-dialect>

# ===============================
# Spring Configuration
# ===============================
spring.main.allow-bean-definition-overriding=true
spring.main.allow-circular-references=true

# ===============================
# Web / Error Configuration
# ===============================
spring.web.error.whitelabel.enabled=false

# ===============================
# Jackson Configuration
# ===============================
spring.jackson.time-zone=<your/timezone>
spring.jackson.date-format=<date:time:format>

# ===============================
# Custom CM Security Configuration
# ===============================
cm.key=<enter_key_here>
cm.overwrite=false
cm.author=<your signature>
cm.timezone=<your/timezone>

`````


