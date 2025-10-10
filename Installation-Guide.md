Welcome to **ComicVault**, your personal open-source comic library manager.  
This guide explains how to install and run ComicVault in two different ways:

1. **Manual build and run** — using Java and Node.js  
2. **Docker deployment** — using preconfigured Docker Compose files  

---

## ⚙️ Prerequisites

Before running ComicVault, make sure to define the required environment variables.  
These variables control authentication, database configuration, and optional logging.

## JTW Configuration

These variables are required for secure JWT (JSON Web Token) authentication.  
They define the secrets used to sign and verify tokens.

You can generate secure random values using:

```bash
openssl rand -base64 32
```

```bash
JWT_ACCESS_SECRET=base64Value
JWT_REFRESH_SECRET=Anotherbase64value
```

## Database Configuration

ComicVault supports either SQLite or PostgreSQL as the main database.
Select one by setting the following environment variables:

```bash
COMIC_VAULT_DB=sqlite        # or 'postgres'
```

If using SQLite, specify the file path:
```bash
COMIC_VAULT_PATH_DB=/path/to/comicvault.db
```

If using PostgreSQL, specify your connection details:
```bash
COMIC_VAULT_URL_DB=jdbc:postgresql://host:5432/comicvault
COMIC_VAULT_USER_DB=comicvault_user
COMIC_VAULT_PASSWORD_DB=your_password
```

## Endpoint Logging [Optional]
For more detailed logs about backend requests, enable endpoint logging.
```bash
LOG_ENDPOINT=request   # options: request, response, all
```



## 🛠️ Build and run

You can choose either build and run manually or use docker  

### Option 1: Build Manually

Make sure you have the following installed:

| Tool | Recommended Version | Description |
|------|----------------------|--------------|
| **Java** | Java(TM) SE Runtime Environment (build 22.0.1+8-16) | Runs the Spring Boot backend |
| **Node.js** | v22.9.0 | Builds and serves the Angular frontend |
| **npm** | (comes with Node.js) | Manages frontend dependencies |

### Option 2: Run with Docker

| Tool | Recommended Version | Description |
|------|----------------------|--------------|
| **Docker Engine** | ≥ 24.x | Container runtime |

---

## 🚀 Option 1: Manual Build and Run

With all the variables set for your setup

### Backend
```bash
cd backend
./mvnw clean install
java -jar target/comicvault-*.jar
```

### Frontend
```bash
cd frontend
npm install
npm run build
npm start
```

If everything went well, you should be able to connect to [localhost:4200](http://localhost:4200)

## 🚀 Option 2: Docker
If you prefer a containerized setup, ComicVault provides Dockerfiles that can be deployed with a Docker Compose YAML file as the following one:

```yaml
services:
  comicvault-backend:
    container_name: comicvault-backend
    build: 
      context: .
      dockerfile: backend/Dockerfile
    volumes:
      - /path/to/your/comics:/comics
      # Mandatory volume
      - /path/to/your/data:/data
      # Useful for JDownloader integration
      - /path/to/jdownloader/config/folderwatch:/crawljobs
    ports:
      - 4001:8080
    environment:
      - BACKEND_ENV=production
      - COMIC_VAULT_DB=sqlite        # or 'postgres'
      - COMIC_VAULT_PATH_DB=/data/comicvault.db
      - COMIC_VAULT_URL_DB=jdbc:postgresql://host:5432/comicvault
      - COMIC_VAULT_USER_DB=comicvault_user
      - COMIC_VAULT_PASSWORD_DB=your_password
      - JWT_ACCESS_SECRET=Base64value
      - JWT_REFRESH_SECRET=Anotherbase64value
 
    networks:
      - comicVault
    restart: unless-stopped

  comicvault-frontend:
    container_name: comicvault-frontend
    build: 
      context: frontend
      dockerfile: Dockerfile
    ports:
      - 4000:4000
    environment:
      - NODE_ENV=production
    networks:
      - comicVault
    restart: unless-stopped

networks:
  comicVault:
    driver: bridge
```



