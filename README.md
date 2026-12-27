# Task Flow

**Full Name:** Abiodun Awoyemi

Task Flow is a full-stack web application for managing daily tasks, built with React, Node.js and PostgreSQL. Users can create tasks, view them, mark them as completed and delete them. It is containerized with Docker and runs as three services using Docker Compose.

| Service	| Technology	| Purpose |
| --------- | ------------- | ------- |
| frontend	| React (Vite), served by Nginx	| Serves the user interface and forwards /api requests |
| backend	| Node.js	| REST API |
| db	| PostgreSQL 17	| Stores the tasks |

## How to build and run it
**Requirements**
- Docker with Docker Compose v2
- Git


### 1. Clone the repository
```sh
git clone https://github.com/devabiodun/docker-assignment.git
cd task-flow
```

- **DockerHub Repository Link:**
    - Frontend - [https://hub.docker.com/r/aagbotemi/taskflow-frontend](https://hub.docker.com/r/aagbotemi/taskflow-frontend)
    - Backend - [https://hub.docker.com/r/aagbotemi/taskflow-backend](https://hub.docker.com/r/aagbotemi/taskflow-backend)

### 2. Create the environment files

These files contain passwords, so they are not committed to Git.

`db.env`, in the root folder:
```sh
POSTGRES_DB=task_flow_db
POSTGRES_USER=<user>
POSTGRES_PASSWORD=<password>
```
`backend/.env:`
```sh
PORT=8080
DB_HOST=db
DB_PORT=5432
DB_NAME=task_flow_db
DB_USER=<user>
DB_PASSWORD=<password>
ALLOWED_ORIGINS=http://localhost:3000
```
The database name, user and password must be the same in both files.

### 3. Build the images
```sh
docker compose build
```

The frontend uses a multi-stage build. The first stage builds the React app with Node.js, and the second stage copies only the built files into an Nginx image. This keeps the final image small.

## How to start the application using Docker Compose

Start all the services in the background:

```sh
docker compose up -d
```

To rebuild the images and start in one step:

```sh
docker compose up -d --build
```

Then open http://localhost:3000.


## Useful commands:
| Command	| What it does |
| --------- | ------------ |
| docker compose ps	| Shows the status of the services |
| docker compose logs -f backend	| Follows the backend logs |
| docker compose logs -f frontend	| Follows the frontend logs |
| docker compose down	| Stops the application and keeps the data |
| docker compose down -v	| Stops the application and deletes the data |
| docker compose down -v --rmi all	| Stops the application and deletes everything, including the database data and the images |

*The services start in order. The backend waits until the database health check passes, and the frontend starts after the backend.*

## How the Docker volume works

PostgreSQL stores its data in a named volume called `db_data`, mounted at `/var/lib/postgresql/data`:

```yaml
services:
  db:
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

Docker manages the volume separately from the container. When the database container is removed and created again, the new container uses the same volume, so the tasks are still there.

To test it:

1. Create a task in the application.
2. Run `docker compose down`.
3. Run `docker compose up -d`.
4. Open the application again. The task is still there.

The frontend and backend do not store data, so they do not need volumes.

## How the containers communicate

Docker Compose creates a default network and connects all three services to it. The containers reach each other by service name, so no IP addresses are needed.

```text
Browser
   |
   |  http://localhost:3000
   v
frontend (Nginx, port 8080)
   |
   |  /api requests -> http://backend:8080
   v
backend (Node.js, port 8080)
   |
   |  db:5432
   v
db (PostgreSQL, port 5432)
```

- **Browser to frontend**: port 3000 on the host is mapped to port 8080 in the frontend container.
- **Frontend to backend**: Nginx forwards requests that start with `/api` to `http://backend:8080`.
- **Backend to database**: the backend connects to `db:5432`, using the values in `backend/.env`.

The database port is not published, so the database cannot be reached from outside Docker.

### Docker Compose Status:
All three services are running, and the database health check is passing.

```bash
docker compose ps
```

| Service  | Container            | Status       | Port               |
| -------- | -------------------- | ------------ | ------------------ |
| db       | `db_container`       | Up (healthy) | Not published      |
| backend  | `backend_container`  | Up           | 8080               |
| frontend | `frontend_container` | Up           | 3000 (public) → 8080 |

### Screenshots: Included in the repository.
![Docker build](screenshots/docker-build.png)
![Docker images](screenshots/docker-images.png)
![DockerHub repo](screenshots/dockerhub-repository.png)
![Docker volumes](screenshots/docker-volumes.png)
![Docker network](screenshots/docker-network.png)
![Docker compose](screenshots/docker-compose.png)

## Brief Explanation:
### 1. How did you use Docker volumes?
I used a named volume called `db_data` to store the PostgreSQL data. It is mounted at `/var/lib/postgresql/data` in the `db` container. The data lives outside the container, so tasks are kept when the container is removed or recreated.

### 2. How did you configure Docker networking?
I used the default network that Docker Compose creates for the project. All three services join it and reach each other by service name. Nginx in the frontend container forwards `/api` requests to `http://backend:8080`, and the backend connects to the database at `db:5432`. The frontend is available on port `3000`.

### 3. What services did you define in Docker Compose?
- `db`: PostgreSQL 17, with a named volume and a health check.
- `backend`: a Node.js API that starts only after the database is healthy.
- `frontend`: a React app built with Vite and served by Nginx, which also forwards API requests to the backend.

### 4. What did you learn from this assignment?
I learned how to use multi-stage builds to keep the final frontend image small, since it contains only Nginx and the built files. I also learned how containers find each other by service name, and how volumes keep data after a container is removed. I also learned to keep passwords in env files instead of in the Compose file or images.

