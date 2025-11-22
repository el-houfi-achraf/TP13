# Service Web SOAP Banque

Ce projet est une application Spring Boot qui expose un service web SOAP pour la gestion de comptes bancaires. Il utilise Spring Data JPA pour la persistance, H2 comme base de données en mémoire, et Apache CXF pour la publication du service SOAP.

![img.png](img.png)

![img_1.png](img_1.png)

![img_2.png](img_2.png)

![img_3.png](img_3.png)

## Fonctionnalités
- Création, consultation et suppression de comptes bancaires via un service SOAP
- Persistance des données avec JPA/Hibernate
- Base H2 accessible via une console web
- Publication du WSDL pour intégration avec des clients SOAP

## Technologies utilisées
- Java 17+
- Spring Boot
- Spring Data JPA
- H2 Database
- Lombok
- Apache CXF (SOAP)
- Maven

## Installation
1. **Cloner le projet**
   ```bash
   git clone <url-du-repo>
   ```
2. **Importer dans votre IDE**
   - Ouvrir le dossier dans IntelliJ, Eclipse ou VS Code.
3. **Vérifier les dépendances Maven**
   - Les dépendances principales sont dans `pom.xml` :
     - spring-boot-starter-web
     - spring-boot-starter-data-jpa
     - h2
     - lombok
     - spring-boot-devtools
     - cxf-core
     - cxf-spring-boot-starter-jaxws

## Configuration
La configuration principale se trouve dans `src/main/resources/application.properties` :

```
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
server.port=8082
```

## Démarrage
1. **Compiler et lancer l’application**
   ```bash
   ./mvnw spring-boot:run
   ```
2. **Accéder à la console H2**
   - URL : [http://localhost:8082/h2-console](http://localhost:8082/h2-console)
   - JDBC URL : `jdbc:h2:mem:testdb`
   - User : `sa` (mot de passe vide)

## Accès au service SOAP
- Le service SOAP est publié à l’URL :
  - [http://localhost:8082/ws?wsdl](http://localhost:8082/ws?wsdl)
- Le WSDL est accessible pour l’intégration avec SoapUI ou tout client SOAP.

## Exemple de requête SOAP (SoapUI)
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.tp13.example.com/">
  <soapenv:Header/>
  <soapenv:Body>
    <ws:createCompte>
      <solde>1500.0</solde>
      <type>COURANT</type>
    </ws:createCompte>
  </soapenv:Body>
</soapenv:Envelope>
```

## Entités principales
- **Compte** :
  - id (Long)
  - solde (double)
  - dateCreation (Date)
  - type (TypeCompte : COURANT, EPARGNE)
- **TypeCompte** : Enumération

## Structure du projet
```
src/main/java/com/example/tp13/
  ├── entities/
  │     ├── Compte.java
  │     └── TypeCompte.java
  ├── repositories/
  │     └── CompteRepository.java
  ├── ws/
  │     └── CompteSoapService.java
  └── config/
        └── CxfConfig.java
src/main/resources/
  └── application.properties
```

## Tests
- Utilisez SoapUI pour tester les opérations SOAP :
  - createCompte
  - getComptes
  - getCompteById
  - deleteCompte

## Remarques
- Les données sont stockées en mémoire (H2) et supprimées à l’arrêt de l’application.
- Pour la production, configurez une base de données persistante (MySQL, PostgreSQL, etc).

## Auteur
- Réalisé par ACHRAF EL HOUFI



