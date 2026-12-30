# Docker Volume and PostgreSQL Database

## 1. Project Overview

This practical demonstrates how to run a PostgreSQL database inside a Docker container and use a named Docker volume to persist database data.

We will create an employee database, insert employee records, delete the database container, recreate it, and verify that the original records are still available.

## 2. Technologies Used

- Docker
- PostgreSQL 16
- Docker Named Volume
- SQL
- Ubuntu (WSL)

## 3. Project Architecture

```text
Docker Host (Ubuntu)
       |
       |
   emp-db Container
       |
       |
 PostgreSQL 16
       |
       |
   emp-data Volume
       |
       |
 Persistent Database Data
```

## 4. Download PostgreSQL Image

Download the official PostgreSQL image:

```bash
docker pull postgres:16
```

Verify the downloaded image:

```bash
docker images
```

## 5. Create Docker Volume

Create a named volume to store database data:

```bash
docker volume create emp-data
```

Verify the volume:

```bash
docker volume ls
```

Inspect the volume:

```bash
docker volume inspect emp-data
```

## 6. Create PostgreSQL Container

Create a PostgreSQL container and attach the named volume:

```bash
docker run -d \
  --name emp-db \
  -e POSTGRES_USER=empuser \
  -e POSTGRES_PASSWORD=devpass123 \
  -e POSTGRES_DB=empdb \
  -p 5432:5432 \
  -v emp-data:/var/lib/postgresql/data \
  postgres:16
```

### Command Explanation

| Option | Description |
|---|---|
| `docker run` | Create and start a container |
| `-d` | Run in background |
| `--name emp-db` | Set container name |
| `POSTGRES_USER` | Database username |
| `POSTGRES_PASSWORD` | Database password |
| `POSTGRES_DB` | Database name |
| `-p 5432:5432` | Map database port |
| `-v emp-data:...` | Attach persistent volume |
| `postgres:16` | PostgreSQL image |

## 7. Verify PostgreSQL Container

Check running containers:

```bash
docker ps
```

Check PostgreSQL logs:

```bash
docker logs emp-db
```

Look for:

```text
database system is ready to accept connections
```

## 8. Connect to PostgreSQL

Connect to the database using the PostgreSQL command-line client:

```bash
docker exec -it emp-db psql -U empuser -d empdb
```

Expected prompt:

```text
empdb=#
```

This means we are connected to the employee database.

## 9. Create Employee Table

Execute the following SQL:

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    department VARCHAR(50),
    salary NUMERIC(10,2)
);
```

Verify the table:

```sql
\dt
```

## 10. Insert Employee Records

Insert three employee records:

```sql
INSERT INTO employees (name, email, department, salary)
VALUES
('Arun', 'arun@gmail.com', 'IT', 35000),
('Priya', 'priya@gmail.com', 'HR', 30000),
('Rahul', 'rahul@gmail.com', 'DevOps', 45000);
```

Expected output:

```text
INSERT 0 3
```

## 11. Display Employee Records

Execute:

```sql
SELECT * FROM employees;
```

Expected result:

```text
 id | name  |      email       | department | salary
----+-------+------------------+------------+--------
  1 | Arun  | arun@gmail.com   | IT         | 35000.00
  2 | Priya | priya@gmail.com  | HR         | 30000.00
  3 | Rahul | rahul@gmail.com  | DevOps     | 45000.00
```

Exit PostgreSQL:

```sql
\q
```

## 12. Verify Docker Volume

List volumes:

```bash
docker volume ls
```

Inspect the volume:

```bash
docker volume inspect emp-data
```

The volume stores PostgreSQL database files outside the container's writable layer.

## 13. Test Database Persistence

### Objective

Verify that database records remain available after deleting and recreating the PostgreSQL container.

### Step 1: Stop the PostgreSQL container

```bash
docker stop emp-db
```

### Step 2: Delete the container

```bash
docker rm emp-db
```

### Step 3: Verify container removal

```bash
docker ps -a
```

The `emp-db` container should no longer appear.

### Step 4: Verify that the volume still exists

```bash
docker volume ls
```

Expected:

```text
DRIVER    VOLUME NAME
local     emp-data
```

### Step 5: Recreate the PostgreSQL container

Use the same volume:

```bash
docker run -d \
  --name emp-db \
  -e POSTGRES_USER=empuser \
  -e POSTGRES_PASSWORD=devpass123 \
  -e POSTGRES_DB=empdb \
  -p 5432:5432 \
  -v emp-data:/var/lib/postgresql/data \
  postgres:16
```

### Step 6: Connect to PostgreSQL again

```bash
docker exec -it emp-db psql -U empuser -d empdb
```

### Step 7: Verify employee records

```sql
SELECT * FROM employees;
```

### Result

All three employee records were available after the original container was deleted and a new container was created using the same named volume.

**Persistence test: SUCCESS**

## 14. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker pull postgres:16` | Download PostgreSQL image |
| `docker images` | List images |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker volume create emp-data` | Create volume |
| `docker volume ls` | List volumes |
| `docker volume inspect emp-data` | Inspect volume |
| `docker logs emp-db` | View container logs |
| `docker stop emp-db` | Stop container |
| `docker rm emp-db` | Remove container |
| `docker volume rm emp-data` | Remove volume |

## 15. Important Concepts Learned

### Docker Image

An image is a template used to create a container.

Example:

```bash
postgres:16
```

### Docker Container

A container is an instance created from an image.

Example:

```text
emp-db
```

### Docker Volume

A volume stores persistent application data independently of a container's lifecycle.

Example:

```text
emp-data
```

### Dockerfile

A Dockerfile contains instructions to build a custom image. It is not required when using an existing PostgreSQL image.

## 16. Production Relevance

In real-world environments, databases contain important application data.

If a database container is deleted or recreated, data stored only in its container layer can be lost.

Named volumes help preserve database data across container replacement.

For production, additional measures are also necessary:

- Database backups and restore testing.
- Secure password and secret management.
- Restricted database network access.
- Monitoring and logging.
- Database replication and disaster recovery where required.

## 17. Security Note

The password `devpass123` is only for this local learning exercise.

Never use this example password in production. Use secure credentials and a secrets management solution.

## 18. Final Learning Outcome

Successfully completed a Docker and PostgreSQL practical covering:

1. Downloading a database image.
2. Creating a named Docker volume.
3. Running PostgreSQL inside a container.
4. Connecting to PostgreSQL.
5. Creating an employee table.
6. Inserting and retrieving records.
7. Deleting the database container.
8. Recreating the container with the same volume.
9. Verifying database persistence.

**Project Status:** Completed - Docker Volume and PostgreSQL Persistence Practical.