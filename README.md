# 🏢 Système de Gestion des Réservations de Salles
Application Java basée sur JPA/Hibernate pour la gestion des réservations de salles de réunion avec recherche multi-critères et pagination.

## 📋 Table des matières

Technologies utilisées
Architecture du projet
Modèle de données
Fonctionnalités
Installation et configuration
Lancer le projet
Résultats des tests

## ⚙️ Installation et configuration
Prérequis

Java 17 ou supérieur
Maven 3.6+
IntelliJ IDEA (recommandé)

Dépendances Maven (pom.xml)
<!-- Hibernate -->
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>5.6.15.Final</version>
</dependency>

<!-- H2 Database -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.1.214</version>
</dependency>

<!-- Jakarta Validation -->
<dependency>
    <groupId>org.hibernate.validator</groupId>
    <artifactId>hibernate-validator</artifactId>
    <version>6.2.5.Final</version>
</dependency>

Configuration JPA (persistence.xml)

<persistence-unit name="gestion-reservations">
    <properties>
        <property name="javax.persistence.jdbc.url" value="jdbc:h2:mem:testdb"/>
        <property name="hibernate.hbm2ddl.auto" value="create-drop"/>
        <property name="hibernate.show_sql" value="true"/>
    </properties>
</persistence-unit>


## 📊 Résultats des tests
Initialisation des données
Données de test initialisées avec succès !


### Test 1 — Salles disponibles par créneau

<img width="962" height="629" alt="Capture d&#39;écran 2026-02-26 215114" src="https://github.com/user-attachments/assets/1bf1ceae-78ff-454d-bdf2-84d3eef17c30" />


<img width="622" height="562" alt="Capture d&#39;écran 2026-02-26 215127" src="https://github.com/user-attachments/assets/665addce-0c6d-4872-8a71-78be2e7682bb" />


### Test 2 — Recherche multi-critères

<img width="599" height="743" alt="Capture d&#39;écran 2026-02-26 215147" src="https://github.com/user-attachments/assets/18c97c90-2b88-4ed3-9164-8605b2a6dc71" />


<img width="613" height="367" alt="Capture d&#39;écran 2026-02-26 215157" src="https://github.com/user-attachments/assets/71016498-5e02-4fca-8d10-5e50b5fcb738" />


### Test 3 — Pagination

<img width="548" height="531" alt="Capture d&#39;écran 2026-02-26 215219" src="https://github.com/user-attachments/assets/85d8d45b-bc3a-4185-b599-cd669fa424eb" />


<img width="552" height="670" alt="Capture d&#39;écran 2026-02-26 215234" src="https://github.com/user-attachments/assets/4f19144e-f53f-4d76-ab51-640e7909eb2f" />

<img width="577" height="491" alt="Capture d&#39;écran 2026-02-26 215255" src="https://github.com/user-attachments/assets/20de93b3-d47e-400f-bd77-e933e9da6d4f" />

### Informations de pagination :

<img width="479" height="204" alt="Capture d&#39;écran 2026-02-26 215302" src="https://github.com/user-attachments/assets/c8d17f2f-6265-4972-834c-37c978d4c768" />



