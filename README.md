#  Projet Étudiants — Architecture Microservices (Partie 3)

##  Description

Ce projet met en œuvre une architecture **microservices complète** basée sur **Spring Boot**, **Spring Cloud**, **Docker**, **Next.js** et une application mobile (**Flutter / React Native**).

L’objectif est de gérer :

* Les **étudiants**
* Les **notes**
* Les **départements**

Le tout en utilisant :

* **Eureka** (service discovery)
* **Feign** (communication inter-services)
* **API Gateway** (point d’entrée unique)
* **Docker Compose** (orchestration)
* **Next.js** (frontend web)
* **Mobile App** (client mobile)

---

##  Architecture

```
                +--------------------+
                |    Frontend        |
                |    (Next.js)       |
                +---------+----------+
                          |
                          |
                +---------v----------+
                |    API Gateway     |
                |   (Port 8080)      |
                +---------+----------+
                          |
        -----------------------------------------
        |                                       |
+-------v--------+                    +----------v--------+
| etudiant-service |                  | grading-service   |
|   (Port 8081)   |                  |   (Port 8082)     |
+-------+--------+                  +----------+--------+
        |                                      |
        -----------+              +-------------
                    |              |
               +----v--------------v----+
               |     Eureka Server      |
               |      (Port 8761)       |
               +------------------------+

        +-------------------+
        |   PostgreSQL      |
        +-------------------+

        +-------------------+
        |      Redis        |
        +-------------------+
```

---

##  Structure du projet

```
/projet-etudiants/
│
├── api-spring-boot/       # Microservice étudiants
├── grading-service/       # Microservice notes
├── eureka-server/         # Service Discovery
├── api-gateway/           # API Gateway
├── frontend/              # Next.js
├── mobile-app/            # Flutter / React Native
├── .github/               # Templates GitHub
├── docker-compose.yml     # Orchestration
└── README.md
```

---

##  Lancement du projet

###  Prérequis

* Docker
* Docker Compose
* Node.js (pour frontend)
* Flutter ou React Native CLI

---

###  Lancer toute l’architecture

```bash
docker compose up --build
```

---

##  Accès aux services

| Service          | URL                   |
| ---------------- | --------------------- |
| API Gateway      | http://localhost:8080 |
| Eureka Dashboard | http://localhost:8761 |
| Frontend Next.js | http://localhost:3000 |

---

##  Endpoints principaux (via API Gateway)

###  Étudiants

```
GET /api/etudiants
GET /api/etudiants/{id}
POST /api/etudiants
PUT /api/etudiants/{id}
DELETE /api/etudiants/{id}
```

###  Notes

```
GET /api/notes
POST /api/notes
PUT /api/notes/{id}
DELETE /api/notes/{id}
```

---

##  Microservices

###  etudiant-service

* Gestion des étudiants
* Connecté à PostgreSQL
* Enregistré dans Eureka

---

###  grading-service

* Gestion des notes
* Vérifie l’existence d’un étudiant via Feign
* Communication avec etudiant-service

---

###  eureka-server

* Registre des services
* URL : http://localhost:8761

---

###  api-gateway

* Point d’entrée unique
* Routage dynamique vers les services

---

##  Application Mobile

### Fonctionnalités

* Affichage des départements
* Filtrage des étudiants par département
* Consommation via API Gateway

---

##  Frontend Next.js

### Pages

* `/etudiants`
* `/departements`

### Technologies

* Next.js (App Router)
* Tailwind CSS
* Axios / Fetch

---

##  Docker

### Services inclus

* PostgreSQL
* Redis
* Eureka Server
* etudiant-service
* grading-service
* API Gateway
* Frontend

---

##  Workflow Git

### Branches

* `main` → production
* `version-3` → développement

### Règles

*  Pas de push direct
*  Pull Request obligatoire
*  Review obligatoire avant merge

---

##  Templates GitHub

###  Issue Template

* Bug report
* Feature request

###  Pull Request Template

* Description
* Lien Jira
* Checklist :

  * [ ] Tests OK
  * [ ] Code propre
  * [ ] Documentation mise à jour

---

##  Bonnes pratiques

* Architecture en couches (Controller, Service, Repository)
* DTO + Mapper
* Gestion des exceptions
* Documentation Swagger

---

##  Jira

* Sprint 3 créé
* User Stories définies :

  * Microservice Notes
  * API Gateway
  * Eureka
  * Frontend
  * Mobile update

---

##  Auteur

* Nom : *Hanin Haj Youssef*

---

##  Validation

 Microservices fonctionnels
 Communication via Eureka + Feign
 API Gateway opérationnelle
 Frontend connecté
 Mobile connecté
 Docker Compose complet

---
