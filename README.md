# Docker 101 Final Project: MongoDB + Mongo Express

This is a take-home final Docker project that you can run after the workshop to revise all key Docker concepts.

In this project, you will run a **multi-container application** using **Docker Compose**:

1. **MongoDB** (Database container)
2. **Mongo Express** (Web UI container to manage MongoDB in browser)

---

## What you will learn

This project covers the following Docker concepts:

- Docker Images and Containers
- Running containers and exposing ports
- Environment variables in containers
- Docker Compose (multi-container setup)
- Docker Networks (service-name communication)
- Docker Volumes (persistent data)
- Debugging using logs and container inspection

---

## Prerequisites

Make sure you have:

- Docker installed and running
- Docker Compose available


Verify Docker works:

```bash
docker --version
docker compose version
```

---

## Services used in this project

### 1) MongoDB (`mongo`)
- Runs a MongoDB database server
- Listens on port `27017`
- Uses a named volume so data remains saved

### 2) Mongo Express (`mongo-express`)
- A web UI to manage MongoDB
- Runs on port `8081`
- Connects to MongoDB using the service name `mongo`

---

## Important Docker Compose concept: networking using service names

Docker Compose creates a private network automatically.

Inside that network, services can communicate using the service name as a hostname.

In this project:

- MongoDB service name is: `mongo`
- Mongo Express connects to MongoDB using: `mongo:27017`

This is why Mongo Express works without needing an IP address.

---

## Ports used

| Service         | Container Port | Host Port | Open in |
|----------------|----------------|----------|---------|
| MongoDB        | 27017          | 27017    | Internal |
| Mongo Express  | 8081           | 8081     | Browser |

---

## Environment variables used

### MongoDB
We create a root admin user with:

- Username: `admin`
- Password: `admin123`

These are set using:

- `MONGO_INITDB_ROOT_USERNAME`
- `MONGO_INITDB_ROOT_PASSWORD`

### Mongo Express
Mongo Express needs credentials to connect to MongoDB:

- `ME_CONFIG_MONGODB_ADMINUSERNAME`
- `ME_CONFIG_MONGODB_ADMINPASSWORD`

And it connects to the MongoDB container using:

- `ME_CONFIG_MONGODB_SERVER=mongo`

---

## Volume used (data persistence)

This project uses a named Docker volume:

- `mongo_data`

It is mounted into MongoDB at:

- `/data/db`

This ensures your database data is NOT lost when containers restart.

---

## How to run the project

### Step 1: Start the stack
From the project root folder:

```bash
docker compose up -d
```

What happens:
- Docker downloads images if not already available
- Starts MongoDB first
- Starts Mongo Express next

### Step 2: Verify containers are running

```bash
docker compose ps
```

Expected:
- `mongo_db` should be running
- `mongo_express` should be running

### Step 3: Open Mongo Express in browser
Open:

http://localhost:8081

If asked for login:
- Username: `admin`
- Password: `admin123`

---

## Create and test a database (practice task)

You can do this using Mongo Express in your browser.

### Example database + collection
- Database: `docker_workshop`
- Collection: `students`

### Example document
Insert this sample record:

```json
{
  "name": "Harsha",
  "club": "GitHub Community GITAM",
  "topic": "Docker 101",
  "year": 2
}
```

---

## Useful commands for debugging

### View logs

All services:

```bash
docker compose logs
```

Only mongo:

```bash
docker compose logs mongo
```

Only mongo-express:

```bash
docker compose logs mongo-express
```

### Enter MongoDB container shell

```bash
docker exec -it mongo_db mongosh -u admin -p admin123 --authenticationDatabase admin
```

Then run inside mongosh:

```javascript
show dbs
use docker_workshop
db.students.insertOne({name: "Test", year: 1})
db.students.find()
```

Exit:

```bash
exit
```

---

## How to stop the project

```bash
docker compose down
```

This stops and removes containers and the network.

**Important:**

Your database data will still be saved because it is stored in a named volume.

---

## Reset database completely (delete volume)

⚠️ **Warning:** this will delete all MongoDB data stored by Docker.

Run:

```bash
docker compose down -v
```

This removes:
- containers
- network
- volume (mongo_data)

---

## Common issues and fixes

### Issue 1: Port already in use

If 27017 or 8081 is already used by another app:

- Stop the other app

OR

- Change the host port in `docker-compose.yml`

Example:

```yaml
ports:
  - "27018:27017"
```

### Issue 2: Mongo Express cannot connect to MongoDB

Check logs:

```bash
docker compose logs mongo-express
```

Make sure:
- MongoDB credentials match
- `ME_CONFIG_MONGODB_SERVER` is exactly `mongo`



---

## Extra tasks (recommended practice)

1. Change password from `admin123` to something else.
2. Add a new service later (like a small Python app) that writes data into MongoDB.
3. Add a healthcheck to MongoDB service.
4. Move credentials into a `.env` file (Compose best practice).

---

## Summary

You have successfully run a real multi-container project using Docker Compose:

- ✅ MongoDB database container
- ✅ Mongo Express UI container

This project includes real-world concepts:
- **Networking** - service-name based communication
- **Volumes** - persistent data storage
- **Environment variables** - configuration management
- **Debugging** - logs and container inspection
