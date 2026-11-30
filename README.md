# EchoRIS — Relational Memory Archive

<p align="center">
  <strong>Every moment has a story. Every story has a connection.</strong>
</p>

<p align="center">
  A personal memory archive designed to preserve moments, connect people and places, and give experiences a meaningful place in your digital history.
</p>

<p align="center">
  <em>Remember more than what happened. Preserve how everything connects.</em>
</p>

---

## ✦ About EchoRIS

Memories are rarely isolated events.

A photograph might remind you of a person. A place might bring back an entire afternoon. A seemingly ordinary moment might become meaningful years later because of the people, emotions, and experiences connected to it.

Yet most digital storage systems treat memories as disconnected files, notes, or entries.

**EchoRIS explores a different approach.**

EchoRIS is a relational memory archive built around the idea that memories become more meaningful when their connections are preserved.

It provides a structured environment where personal moments can be recorded, organized, revisited, and connected with the people and places associated with them.

Rather than functioning as another conventional notes application, EchoRIS aims to create a digital space that feels like exploring a personal archive.

## ✧ The Vision

Imagine opening an archive and finding more than a list of saved memories.

You could explore:

- **Memories** — moments, experiences, stories, and personal reflections.
- **People** — individuals associated with different chapters of your life.
- **Places** — locations connected to meaningful experiences.
- **Timeline** — memories arranged across time.
- **Connections** — relationships between memories, people, and places.

The goal is to make personal history easier to preserve, explore, and understand.

## ✦ Core Features

### 01. Personal Memory Archive
Create and maintain individual memory entries with titles, descriptions, timestamps, and associated information.

### 02. People & Places
Organize the people and locations connected to your memories instead of leaving that context scattered across separate entries.

### 03. Relational Memory Structure
Connect memories with people, places, and tags through dedicated relational database tables.

### 04. Timeline Exploration
Explore recorded experiences through a chronological perspective.

### 05. Privacy-Oriented Architecture
Private-by-default memory visibility and database-level user isolation form an important part of the project's architecture.

### 06. Immersive Interface
A dark visual environment, atmospheric elements, subtle motion, and carefully designed archive-inspired components make exploring the application feel distinct from conventional CRUD interfaces.

## ✧ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19 |
| Build Tool | Vite |
| Styling | Tailwind CSS v4 |
| Motion | Motion |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL |
| Database Driver | node-postgres (`pg`) |
| Authentication | JWT, bcryptjs |
| Security | Helmet, express-rate-limit |
| Version Control | Git, GitHub |

## ✦ Database Architecture

The database is at the heart of EchoRIS.

Instead of storing every relationship as unstructured text, the application uses a relational PostgreSQL design.

### Core Tables

| Table | Responsibility |
|---|---|
| `users` | User accounts and authentication data |
| `memories` | Individual memory records |
| `people` | People associated with memories |
| `places` | Locations associated with memories |
| `tags` | Memory categorization |
| `memory_people` | Memory-to-person relationships |
| `memory_places` | Memory-to-place relationships |
| `memory_tags` | Memory-to-tag relationships |

### Relational Model

A memory can be associated with multiple people, places, and tags.

These many-to-many relationships are represented through junction tables, allowing the archive to grow without duplicating relationship data.

```text
                  USERS
                    |
                    |
                 MEMORIES
                /    |    \
               /     |     \
              /      |      \
       PEOPLE       PLACES     TAGS
          |            |         |
          |            |         |
    MEMORY_PEOPLE  MEMORY_PLACES  MEMORY_TAGS
```

### Database Security

Privacy is not treated as merely a frontend feature.

EchoRIS incorporates PostgreSQL Row-Level Security (RLS) policies designed to restrict access to records according to the authenticated user's identity.

The backend also uses user-scoped database transactions to establish the database session context used by these policies.

This architecture is intended to provide an additional layer of protection beyond application-level authorization.

## ✧ Application Architecture

```text
                 ECHORIS
                    |
          +---------+---------+
          |                   |
       FRONTEND             BACKEND
          |                   |
     React + Vite        Express.js
          |                   |
     User Interface       Authentication
          |               API Routes
     Memory Views         Middleware
          |                   |
          +---------+---------+
                    |
                PostgreSQL
                    |
           Relational Data Model
                    |
              RLS Policies
```

## ✦ Project Structure

```text
EchoRIS_2.0/
│
├── public/
│   └── echoris_orbs.png
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── sections/
│   ├── ...
│   └── main.jsx
│
├── server/
│   ├── config/
│   ├── middleware/
│   ├── routes/
│   ├── ...
│   └── server.js
│
├── database-backup/
│
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

*The structure above is a high-level representation; individual folders and files may evolve during development.*

## ✧ Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/rohitrohith19kanchi-design/EchoRIS_2.0.git
```

### 2. Navigate into the project

```bash
cd EchoRIS_2.0
```

### 3. Install frontend dependencies

```bash
npm install
```

### 4. Configure the backend

Navigate into the server directory:

```bash
cd server
npm install
```

Create a `.env` file inside `server/` using the environment variables expected by the backend:

```env
PORT=5000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=echoris
DB_USER=postgres
DB_PASSWORD=your_database_password

JWT_SECRET=your_secure_secret
```

Use your own local database credentials. Never commit `.env` files, passwords, or private credentials.

### 5. Start the backend

From the `server/` directory:

```bash
npm run dev
```

### 6. Start the frontend

Open another terminal in the project root:

```bash
npm run dev
```

Vite will display the local development URL in the terminal.

*Note: A correctly configured PostgreSQL database, including the required schema and security policies, is necessary for full application functionality.*

## ✦ Security Considerations

EchoRIS is designed with privacy and secure data handling in mind.

Current architectural measures include:

- Password hashing using bcryptjs.
- JWT-based authentication.
- HTTP security headers through Helmet.
- Rate limiting for API protection.
- User-scoped database transactions.
- PostgreSQL Row-Level Security policies.
- Environment-based configuration for sensitive credentials.

Security is an ongoing development priority, and the architecture will continue to evolve as the application moves toward deployment.

## ✧ Development Roadmap

EchoRIS is an evolving project. The following areas represent its intended direction.

- [x] Initial frontend architecture.
- [x] Memory archive interface.
- [x] People and places exploration views.
- [x] Timeline and relational exploration concepts.
- [x] PostgreSQL relational database design.
- [x] Backend authentication foundation.
- [x] User-scoped database security foundation.
- [ ] Complete cloud database migration.
- [ ] Production deployment.
- [ ] Complete end-to-end testing.
- [ ] Expand memory discovery and relationship exploration.
- [ ] Improve archive management and user experience.

## ✦ Why This Project?

EchoRIS is an exploration of how relational database design can support something deeply personal.

Building it involves more than creating interfaces and connecting API endpoints. It brings together:

- Relational database modeling.
- Many-to-many relationships.
- Authentication and authorization.
- PostgreSQL Row-Level Security.
- Full-stack application architecture.
- Privacy-oriented data handling.
- Interactive frontend experiences.

It is an ongoing opportunity to understand how thoughtful engineering decisions shape real products.

## ✧ Project Status

**Active Development**

EchoRIS is currently evolving through its development and infrastructure stages. Features, architecture, and deployment capabilities may change as development progresses.

## ✦ Author

**Rohith Kanchi**

Computer Science Engineering Student

[GitHub Profile](https://github.com/rohitrohith19kanchi-design)

## ✧ Closing Note

> Some things are worth remembering. Some connections are worth preserving. And some moments deserve a place beyond the passage of time.

**EchoRIS — A place where memories find their connections.**
