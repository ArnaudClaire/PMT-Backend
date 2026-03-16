# Project Management Tool (PMT)

Plateforme collaborative de gestion de projet pour equipes de developpement.

## Prerequis

- Java 17
- Maven Wrapper fourni par le projet (`mvnw`, `mvnw.cmd`)
- Docker Desktop si vous souhaitez lancer PostgreSQL ou toute la stack avec Docker

## Demarrage rapide

### Lancer les tests

Les tests d'integration utilisent H2 en memoire, donc PostgreSQL n'est pas necessaire.

Sous Windows :

```powershell
.\mvnw.cmd test
```

Sous macOS / Linux :

```bash
./mvnw test
```

### Demarrer le backend en local

L'application lit la configuration de base de donnees depuis les variables d'environnement du fichier `.env`.

1. Demarrez PostgreSQL avec Docker :

```powershell
docker compose up -d postgres
```

1. Chargez les variables d'environnement du `.env` dans votre terminal.

2. Lancez Spring Boot :

Sous Windows :

```powershell
.\mvnw.cmd spring-boot:run
```

Sous macOS / Linux :

```bash
./mvnw spring-boot:run
```

L'API sera accessible sur `http://localhost:8080`.

### Demarrer toute la stack avec Docker

```powershell
docker compose up --build
```

Dans ce cas :

- le backend est expose sur `http://localhost:8081`
- PostgreSQL est expose sur le port `5433`

## Stack technique

Frontend :

- Angular

Backend :

- Spring Boot

Base de donnees :

- PostgreSQL

CI/CD :

- GitHub Actions

Conteneurisation :

- Docker

---

## Architecture du modele metier

Le diagramme UML ci-dessous represente les entites principales du systeme
Project Management Tool (PMT) ainsi que leurs relations.

```mermaid
classDiagram
direction TB

class BaseEntity {
  <<abstract>>
  +Long id
  +Timestamp createdAt
  +Timestamp updatedAt
}

class User {
  +String username
  +String email
  +String passwordHash
  +register(username, email, password)
  +login(email, password)
}

class Project {
  +String name
  +String description
  +LocalDate startDate
  +createProject(name, description, startDate)
}

class ProjectMember {
  +ProjectRole role
  +Timestamp joinedAt
  +assignRole(role)
}

class ProjectInvitation {
  +String email
  +ProjectRole role
  +InvitationStatus status
  +sendInvitation()
  +accept()
  +decline()
}

class Task {
  +String title
  +String description
  +TaskStatus status
  +TaskPriority priority
  +LocalDate dueDate
  +LocalDate endDate
  +updateTask()
  +assignTo(user)
}

class TaskHistory {
  +TaskHistoryAction actionType
  +String fieldName
  +String oldValue
  +String newValue
  +recordChange()
}

class Notification {
  +NotificationType type
  +NotificationStatus status
  +String message
  +Timestamp sentAt
  +send()
}

class ProjectRole {
  <<enumeration>>
  ADMIN
  MEMBER
  OBSERVER
}

class InvitationStatus {
  <<enumeration>>
  PENDING
  ACCEPTED
  DECLINED
}

class TaskStatus {
  <<enumeration>>
  TODO
  IN_PROGRESS
  DONE
}

class TaskPriority {
  <<enumeration>>
  LOW
  MEDIUM
  HIGH
}

class TaskHistoryAction {
  <<enumeration>>
  CREATED
  UPDATED
  ASSIGNED
  STATUS_CHANGED
  COMPLETED
}

class NotificationType {
  <<enumeration>>
  TASK_ASSIGNED
  INVITATION_SENT
}

class NotificationStatus {
  <<enumeration>>
  SENT
  READ
}

BaseEntity <|-- User
BaseEntity <|-- Project
BaseEntity <|-- ProjectMember
BaseEntity <|-- ProjectInvitation
BaseEntity <|-- Task
BaseEntity <|-- TaskHistory
BaseEntity <|-- Notification

Project *-- Task : contient
Task *-- TaskHistory : historique
Project *-- ProjectMember : membres
User *-- Notification : possede
Project o-- ProjectInvitation : invitations

User "1" --> "0..*" Project : cree
User "1" --> "0..*" ProjectMember : participe
User "1" --> "0..*" Task : cree
User "0..1" --> "0..*" Task : assigne
User "1" --> "0..*" TaskHistory : modifie
Task "1" --> "0..*" Notification : declenche

ProjectMember --> ProjectRole
ProjectInvitation --> InvitationStatus
Task --> TaskStatus
Task --> TaskPriority
TaskHistory --> TaskHistoryAction
Notification --> NotificationType
Notification --> NotificationStatus
```
