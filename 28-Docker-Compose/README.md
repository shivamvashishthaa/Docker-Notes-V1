# Docker Compose

## 1. Introduction to Docker Compose

Jab hum ek application deploy karte hain, toh usually multiple services involved hoti hain.

Example: Three-Tier Application

1. Frontend
2. Backend
3. Database

In services ko manually Docker commands se run karne ke liye humein multiple commands execute karni padti hain.

### Manual Docker approach

Har service ke liye humein:

- Docker image pull ya build karni hoti hai.
- Container create aur run karna hota hai.
- Port mapping define karni hoti hai.
- Environment variables pass karne hote hain.
- Docker network create karna hota hai.
- Volumes create aur mount karne hote hain.
- Containers stop aur remove karne hote hain.

Example:

```bash
docker network create app-network

docker volume create mysql-data

docker run -d \
  --name mysql-db \
  --network app-network \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql:8.0

docker run -d \
  --name backend \
  --network app-network \
  -p 3000:3000 \
  backend-image

docker run -d \
  --name frontend \
  --network app-network \
  -p 8080:80 \
  frontend-image
```

Application ko stop aur remove karne ke liye bhi multiple commands execute karni padti hain.

Yahi problem Docker Compose solve karta hai.

### What is Docker Compose?

Docker Compose Docker ka tool hai jo multiple containers/services ko ek YAML configuration file ke through define aur manage karne deta hai.

Hum application ki requirements ek file mein define kar dete hain.

Docker Compose us configuration ke according:

- Images pull ya build karta hai.
- Containers create aur start karta hai.
- Networks create karta hai.
- Volumes create aur mount karta hai.
- Environment variables configure karta hai.
- Services ke dependencies manage karta hai.

**Mental Model:**

Docker Compose = Application Infrastructure ki Recipe Book.

Jaise recipe book mein ingredients aur preparation steps defined hote hain, waise hi Compose file mein application ki services aur unki configuration defined hoti hai.

---

## 2. Docker Compose File Structure

Docker Compose configuration YAML format mein likhi jaati hai.

Common file names:

```text
compose.yaml
compose.yml
docker-compose.yaml
docker-compose.yml
```

Modern Docker Compose mein `compose.yaml` recommended file name hai.

Basic structure:

```yaml
services:
  frontend:
    image: nginx

  backend:
    image: node
```

### Important Components

| Component | Purpose |
|---|---|
| services | Application ki services define karta hai |
| image | Container ke liye image specify karta hai |
| build | Dockerfile se image build karta hai |
| ports | Host aur container port mapping |
| environment | Environment variables define karta hai |
| volumes | Persistent storage ya file mounting |
| networks | Services ke beech networking |
| depends_on | Service dependencies define karta hai |
| healthcheck | Service ki health check karta hai |

---

## 3. Example 1 – Basic Nginx Container

Sabse pehle manually Docker command samajhte hain.

### Step 1: Docker Run Command

```bash
docker run -d \
  -p 8082:80 \
  --name nginx-app \
  nginx
```

Explanation:

| Command | Purpose |
|---|---|
| docker run | Container create aur start karta hai |
| -d | Background mein run karta hai |
| -p 8082:80 | Host port 8082 ko container port 80 se map karta hai |
| --name | Container ka naam define karta hai |
| nginx | Docker image |

Port mapping:

```text
Browser
   |
   v
localhost:8082
   |
   v
Container Port 80
   |
   v
Nginx
```

### Step 2: Equivalent Compose File

`compose.yaml`

```yaml
services:
  nginx-app:
    image: nginx
    ports:
      - "8082:80"
```

Yahan:

- `services` application services define karta hai.
- `nginx-app` service ka logical naam hai.
- `image` batata hai kaunsi image use karni hai.
- `ports` host aur container port map karta hai.

### Step 3: Start Application

```bash
docker compose up -d
```

Is command se Docker Compose:

1. Image locally check karega.
2. Image available nahi hai toh pull karega.
3. Container create karega.
4. Port mapping configure karega.
5. Container start karega.

### Step 4: Verify

```bash
docker ps

docker network ls
```

Container inspect karne ke liye:

```bash
docker inspect nginx-app
```

### Step 5: Stop and Remove

```bash
docker compose down
```

Ye command Compose project ke containers aur default network ko remove karti hai.

**Important:** `docker compose down` normally named volumes remove nahi karta.

### First Example Summary

| Manual Docker | Docker Compose |
|---|---|
| docker run | docker compose up -d |
| docker stop | docker compose down |
| docker rm | docker compose down |
| docker network create | Automatically managed network |

---

## 4. Docker Compose Automatically Creates a Network

Docker Compose ki important features mein se ek hai automatic networking.

Jab hum Compose file ke through application start karte hain, toh Compose normally ek default project network create karta hai.

Example:

```yaml
services:
  frontend:
    image: nginx

  backend:
    image: node
```

Compose automatically ek network create karega aur dono services ko us network se connect karega.

Verify:

```bash
docker network ls
```

Network inspect:

```bash
docker network inspect <network-name>
```

Iske andar frontend aur backend containers connected milenge.

### Service-to-Service Communication

Custom Compose network mein services ek doosre ko service name ke through access kar sakti hain.

Example:

```text
frontend
    |
    | HTTP Request
    v
backend:3000
```

Backend ko access karne ke liye:

```text
http://backend:3000
```

Yahan `backend` Compose service name hai.

**Important:** Containers ke andar `localhost` ka matlab current container hota hai, doosra container nahi.

---

## 5. Example 2 – Multiple Services with Docker Compose

Ab hum frontend aur backend ko ek saath run karenge.

### Step 1: Manual Approach

Pehle network create karte hain:

```bash
docker network create new-net
```

Backend container:

```bash
docker run -d \
  --name backend \
  --network new-net \
  hashicorp/http-echo \
  -text="Hello World"
```

Frontend container:

```bash
docker run -d \
  --name web-app \
  --network new-net \
  -p 8082:80 \
  nginx
```

Verify:

```bash
docker ps

docker network inspect new-net
```

Dono containers same network mein hone chahiye.

### Step 2: Equivalent Compose File

```yaml
services:

  frontend:
    image: nginx
    ports:
      - "8082:80"

  backend:
    image: hashicorp/http-echo
    command: ["-text=Hello World"]
```

### Important: command vs commands

Compose mein correct property `command` hai, `commands` nahi.

Incorrect:

```yaml
services:
  backend:
    commands: ["-text=Hello World"]
```

Correct:

```yaml
services:
  backend:
    command: ["-text=Hello World"]
```

`command` container ke runtime command ko define ya override karta hai.

### Step 3: Start Services

```bash
docker compose up -d
```

Verify:

```bash
docker ps

docker network ls
```

### Step 4: Inspect Network

```bash
docker network inspect <project-network>
```

Dono services ke containers same Compose network mein connected honge.

### Step 5: Stop Services

```bash
docker compose down
```

Compose containers aur automatically created network remove kar dega.

### Benefits

- Multiple containers ek file mein define ho jaate hain.
- Networking automatically manage hoti hai.
- Configuration version control mein rakh sakte hain.
- Application ko easily restart kar sakte hain.
- Manual commands repeat nahi karni padti.

---

## 6. Example 3 – Docker Compose with MySQL Volume

Ab hum database ke saath persistent storage configure karenge.

Database container remove hone ke baad bhi data safe rehna chahiye.

### Step 1: Create Volume

Manual approach:

```bash
docker volume create mysql-data
```

Verify:

```bash
docker volume ls
```

### Step 2: Run MySQL Container

```bash
docker run -d \
  --name mysql-db \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=password \
  mysql:8.0
```

Explanation:

| Configuration | Purpose |
|---|---|
| mysql-data | Named Docker volume |
| /var/lib/mysql | MySQL data directory |
| MYSQL_ROOT_PASSWORD | Root account password |
| mysql:8.0 | MySQL image |

### Step 3: Create Database

Container ke andar enter karein:

```bash
docker exec -it mysql-db bash
```

MySQL login:

```bash
mysql -u root -p
```

Database create karein:

```sql
CREATE DATABASE new_data;

SHOW DATABASES;
```

Ab `new_data` database create ho gaya.

### Step 4: Remove Container

```bash
docker stop mysql-db

docker rm mysql-db
```

Check volume:

```bash
docker volume ls
```

`mysql-data` abhi bhi available hoga.

Reason: Container aur named volume ka lifecycle alag hai.

### Step 5: Docker Compose Configuration

```yaml
services:

  db:
    image: mysql:8.0

    environment:
      MYSQL_ROOT_PASSWORD: password

    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
    external: true
```

### Understanding external: true

Is configuration ka matlab hai ki Compose ko existing external volume use karna hai.

```yaml
volumes:
  mysql-data:
    external: true
```

Isliye volume pehle se create hona chahiye:

```bash
docker volume create mysql-data
```

Agar volume exist nahi karta, Compose error dega.

### Step 6: Start Again

```bash
docker compose up -d
```

Container start hone ke baad:

```bash
docker ps
```

Volume mounting verify karein:

```bash
docker inspect <container-name>
```

`Mounts` section mein source aur destination check karein.

Database login karke verify karein:

```bash
docker exec -it <container-name> mysql -u root -p
```

```sql
SHOW DATABASES;
```

`new_data` database abhi bhi present hona chahiye.

**Conclusion:** Container delete hone ke baad bhi named volume mein stored data survive karta hai.

---

## 7. Example 4 – Docker Compose with Build and Environment Variables

Ab tak hum existing images use kar rahe the.

Lekin developers apne application ke liye custom Docker image bhi build karte hain.

Docker Compose directly Dockerfile se image build kar sakta hai.

### Application Structure

```text
python-app/
│
├── Dockerfile
├── app.py
└── compose.yaml
```

### Step 1: Python Application

`app.py`

```python
import os
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    environment = os.getenv("ENV", "unknown")
    return f"Your environment is {environment}"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Application environment variable read karti hai.

### Step 2: Dockerfile

```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY . .

RUN pip install flask

EXPOSE 5000

CMD ["python", "app.py"]
```

Explanation:

- `FROM`: Base image.
- `WORKDIR`: Working directory.
- `COPY`: Application files copy karta hai.
- `RUN`: Flask install karta hai.
- `EXPOSE`: Intended application port document karta hai.
- `CMD`: Application start karta hai.

### Step 3: Manual Build

```bash
docker build -t python-app .
```

Container run:

```bash
docker run -d \
  --name python-container \
  -p 5000:5000 \
  -e ENV=production \
  python-app
```

Environment verify:

```bash
docker inspect python-container
```

Logs:

```bash
docker logs python-container
```

Application test:

```bash
curl http://localhost:5000
```

Expected response:

```text
Your environment is production
```

### Step 4: Docker Compose Configuration

`compose.yaml`

```yaml
services:

  app:
    build:
      context: .

    ports:
      - "5000:5000"

    environment:
      ENV: production
```

### Understanding build and context

```yaml
build:
  context: .
```

- `build` Docker Compose ko image build karne ke liye kehta hai.
- `context: .` current directory ko build context banata hai.
- Default Dockerfile name `Dockerfile` hota hai.

Agar Dockerfile ka naam ya location different ho, toh `dockerfile` property specify kar sakte hain.

### Step 5: Build and Start

```bash
docker compose up --build -d
```

Ye command:

1. Dockerfile se image build karegi.
2. Container create karegi.
3. Environment variable configure karegi.
4. Port mapping karegi.
5. Container background mein start karegi.

### Step 6: Verify

```bash
docker ps

docker logs <container-name>
```

Application test:

```bash
curl http://localhost:5000
```

### Step 7: Code Changes ke Baad Rebuild

Agar application code change hua hai:

```bash
docker compose up --build -d
```

Compose image rebuild kar sakta hai aur changed configuration/image ke according container recreate kar sakta hai.

**Important:** `docker compose up -d` apne aap har code change par image rebuild nahi karta. Build force karne ke liye `--build` use karein.

---

## 8. Example 5 – Complete Three-Tier Application

Ab hum multiple concepts ko combine karenge:

- Frontend
- Backend
- MySQL Database
- Custom Network
- Named Volume
- Dockerfile Build
- Environment Variables
- Healthcheck
- depends_on
- Initialization SQL Script

Application architecture:

```text
             USER
               |
               v
         FRONTEND
          Port 8080
               |
               v
          BACKEND
          Port 3000
               |
               v
          MYSQL DB
          Port 3306
               |
               v
        NAMED VOLUME
```

### 8.1 Project Structure

```text
data-bridge-light/
│
├── compose.yaml
│
├── db/
│   ├── Dockerfile
│   └── init.sql
│
├── backend/
│   ├── Dockerfile
│   └── application files
│
└── frontend/
    ├── Dockerfile
    └── application files
```

### 8.2 Create Custom Network

Compose configuration:

```yaml
networks:
  datab-bridge-net:
    driver: bridge
```

Purpose:

- Services ko common network mein connect karna.
- Service-to-service communication allow karna.
- Application network ko separate rakhna.

### 8.3 Create Database Volume

```yaml
volumes:
  datab-bridge-db-vol:
```

Purpose:

MySQL database ka data container ke writable layer se independent store karna.

### 8.4 Database Service

```yaml
services:

  db:
    image: mysql:8.0

    container_name: mysql-db

    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: app_db

    volumes:
      - datab-bridge-db-vol:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro

    networks:
      - datab-bridge-net
```

Explanation:

**image**

MySQL 8.0 image use hogi.

**container_name**

Container ka explicit naam define karta hai.

**environment**

Database initialization ke liye required variables pass karta hai.

**volumes**

Do mount configure kiye gaye hain:

1. Named volume for persistent MySQL data.
2. Initialization SQL script ko container mein mount karna.

**networks**

Database ko custom network se connect karta hai.

### 8.5 Database Initialization Script

`db/init.sql`

```sql
CREATE DATABASE IF NOT EXISTS app_db;

USE app_db;

CREATE TABLE IF NOT EXISTS messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message VARCHAR(255) NOT NULL
);
```

MySQL official image first-time initialization par `/docker-entrypoint-initdb.d/` ke andar supported initialization scripts execute karti hai.

Important: Ye scripts normally tabhi execute hoti hain jab database data directory empty ho. Existing populated volume par container restart karne se script dobara automatically execute nahi hoti.

### 8.6 Backend Service

```yaml
  backend:
    build:
      context: ./backend

    container_name: api-server

    ports:
      - "3000:3000"

    environment:
      DB_HOST: db
      DB_USER: root
      DB_PASSWORD: root
      DB_NAME: app_db

    networks:
      - datab-bridge-net

    depends_on:
      db:
        condition: service_healthy
```

Explanation:

**build**

```yaml
build:
  context: ./backend
```

Backend ki Dockerfile `backend` directory mein present hai.

**ports**

```yaml
ports:
  - "3000:3000"
```

Host port 3000 ko container port 3000 se map karta hai.

**environment**

Backend ko database connection details provide karta hai.

Important:

```yaml
DB_HOST: db
```

Yahan `db` Compose service name hai. Backend isi naam se database ko Docker network par resolve kar sakta hai.

**depends_on**

```yaml
depends_on:
  db:
    condition: service_healthy
```

Backend ko database healthy hone ke baad start karne ke liye configure karta hai.

### 8.7 Database Healthcheck

Database service ke andar:

```yaml
    healthcheck:
      test:
        - CMD-SHELL
        - 'mysqladmin ping -h 127.0.0.1 -uroot -p"$${MYSQL_ROOT_PASSWORD}" --silent'
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s
```

Explanation:

| Property | Meaning |
|---|---|
| test | Healthcheck command |
| interval | Kitne interval par check hoga |
| timeout | Ek check kitni der mein complete hona chahiye |
| retries | Consecutive failures ke baad unhealthy mark karna |
| start_period | Initial startup grace period |

`mysqladmin ping` MySQL server availability check karta hai.

`$$` Compose ko variable expansion defer karne ke liye use hota hai, taaki variable container ke andar shell expand kare.

Healthcheck successful hone par database `healthy` state mein aa sakta hai.

### 8.8 Frontend Service

```yaml
  frontend:
    build:
      context: ./frontend

    container_name: web-ui

    ports:
      - "8080:80"

    networks:
      - datab-bridge-net

    depends_on:
      backend:
        condition: service_started
```

Explanation:

- Frontend Dockerfile se build hoga.
- Host port 8080 container port 80 se map hoga.
- Frontend custom network use karega.
- Backend container start hone ke baad frontend start hoga.

`service_started` ka matlab backend container start ho gaya hai; iska matlab ye nahi ki backend application fully ready hai.

Agar frontend ko backend readiness bhi required ho, toh backend ke liye healthcheck aur `service_healthy` condition configure karni chahiye.

### 8.9 Complete Compose Configuration

Neeche saare components ko ek file mein combine kiya gaya hai:

```yaml
services:

  # MySQL database service
  db:
    image: mysql:8.0
    container_name: mysql-db

    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: app_db

    volumes:
      - datab-bridge-db-vol:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro

    networks:
      - datab-bridge-net

    healthcheck:
      test:
        - CMD-SHELL
        - 'mysqladmin ping -h 127.0.0.1 -uroot -p"$${MYSQL_ROOT_PASSWORD}" --silent'
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s

  # Backend API service
  backend:
    build:
      context: ./backend

    container_name: api-server

    ports:
      - "3000:3000"

    environment:
      DB_HOST: db
      DB_USER: root
      DB_PASSWORD: root
      DB_NAME: app_db

    networks:
      - datab-bridge-net

    depends_on:
      db:
        condition: service_healthy

  # Frontend service
  frontend:
    build:
      context: ./frontend

    container_name: web-ui

    ports:
      - "8080:80"

    networks:
      - datab-bridge-net

    depends_on:
      backend:
        condition: service_started

# Application network
networks:
  datab-bridge-net:
    driver: bridge

# Persistent database volume
volumes:
  datab-bridge-db-vol:
```

Note: Ye illustrative configuration hai. Actual application ke Dockerfiles, backend database driver/configuration, frontend API URL aur initialization script ko project ke code ke saath match karna zaroori hai.

---

## 9. Start Complete Application

Project root directory mein execute karein:

```bash
docker compose up -d
```

Agar images rebuild karni hain:

```bash
docker compose up --build -d
```

Compose dependency order aur health conditions ke according services start karega.

Expected logical startup:

```text
1. Network and Volume setup
          |
          v
2. Database Container
          |
          v
3. Database Healthcheck
          |
          v
4. Backend Container
          |
          v
5. Frontend Container
```

### Verify Containers

```bash
docker ps
```

### Verify Compose Services

```bash
docker compose ps
```

### Verify Logs

```bash
docker compose logs

docker compose logs db

docker compose logs backend

docker compose logs frontend
```

Live logs:

```bash
docker compose logs -f
```

### Verify Network

```bash
docker network ls
```

```bash
docker network inspect <network-name>
```

Check karein ki teeno containers same custom network mein connected hain.

### Verify Volume

```bash
docker volume ls
```

Database volume inspect:

```bash
docker volume inspect <volume-name>
```

---

## 10. Data Persistence Test

Ab sabse important practical test karte hain.

### Step 1: Application mein Data Insert Karein

Frontend se ek message insert karein.

Example:

```text
Hello Docker Compose
```

### Step 2: Data Fetch Karein

Frontend se fetch operation execute karein.

Inserted data visible hona chahiye.

### Step 3: Compose Down

```bash
docker compose down
```

Is command se:

- Frontend container remove hoga.
- Backend container remove hoga.
- Database container remove hoga.
- Compose-created network remove hoga.

Lekin named volume normally preserve rahega.

### Step 4: Application Restart

```bash
docker compose up -d
```

Services dobara create aur start hongi.

### Step 5: Data Verify

Frontend refresh karein aur database se records fetch karein.

Purana data available hona chahiye.

**Reason:** Data MySQL container ke writable layer mein nahi, named volume mein store hua tha.

### Important Commands

```bash
# Stop and remove Compose containers and networks
docker compose down

# Start services again
docker compose up -d

# Remove containers, networks and named volumes
docker compose down -v
```

**Warning:** `docker compose down -v` named volumes ko remove kar sakta hai. Database data permanently lose ho sakta hai. Is command ko production ya important data par bina backup ke execute nahi karna chahiye.

---

## 11. Important Docker Compose Commands

| Command | Purpose |
|---|---|
| `docker compose up` | Services create/start karta hai |
| `docker compose up -d` | Background mein services start karta hai |
| `docker compose up --build -d` | Images build karke services start karta hai |
| `docker compose down` | Containers aur networks remove karta hai |
| `docker compose ps` | Compose services ka status |
| `docker compose logs` | Service logs |
| `docker compose logs -f` | Live logs follow karta hai |
| `docker compose stop` | Services stop karta hai, containers remove nahi karta |
| `docker compose start` | Existing stopped containers start karta hai |
| `docker compose restart` | Services restart karta hai |
| `docker compose build` | Images build karta hai |
| `docker compose pull` | Images pull karta hai |
| `docker compose config` | Compose configuration validate/render karta hai |
| `docker compose exec` | Running service ke container mein command execute karta hai |
| `docker compose down -v` | Containers, networks aur associated named volumes remove kar sakta hai |

### Useful Examples

```bash
docker compose config
```

Configuration validation aur resolved Compose model dekhne ke liye.

```bash
docker compose exec db bash
```

Database service ke container mein shell open karne ke liye.

```bash
docker compose exec db mysql -u root -p
```

Running database container se MySQL client open karne ke liye.

---

## 12. Common Errors and Troubleshooting

### 12.1 YAML Indentation Error

Incorrect:

```yaml
services:
frontend:
  image: nginx
```

Correct:

```yaml
services:
  frontend:
    image: nginx
```

YAML mein indentation hierarchy define karti hai.

### 12.2 Wrong Property Name

Incorrect:

```yaml
services:
  backend:
    commands:
      - echo hello
```

Correct:

```yaml
services:
  backend:
    command:
      - echo
      - hello
```

### 12.3 Environment Variable Format

Map format:

```yaml
environment:
  DB_HOST: db
  DB_USER: root
```

List format:

```yaml
environment:
  - DB_HOST=db
  - DB_USER=root
```

Dono valid formats hain.

### 12.4 External Volume Not Found

Error ka reason:

Compose file mein:

```yaml
volumes:
  mysql-data:
    external: true
```

Lekin Docker volume exist nahi karta.

Solution:

```bash
docker volume create mysql-data
```

### 12.5 Container Running but Application Not Ready

Sirf `depends_on` use karne se database readiness guarantee nahi hoti.

Solution:

- Database par healthcheck define karein.
- Backend dependency mein `condition: service_healthy` use karein.
- Application mein database connection retry logic bhi rakhein.

### 12.6 Port Already in Use

Agar host port 8080 kisi aur process/container ke paas hai, Compose container start nahi kar payega.

Check:

```bash
docker ps
```

Host process check:

```bash
sudo ss -lntp
```

Compose port mapping change kar sakte hain:

```yaml
ports:
  - "8081:80"
```

### 12.7 Image Build Changes Reflect Nahi Ho Rahe

Code changes ke baad:

```bash
docker compose up --build -d
```

Build logs inspect karein:

```bash
docker compose build
```

---

## 13. Important Technical Clarifications

### 13.1 Compose Network aur Project Name

Compose normally project name ke basis par resources create karta hai.

Example:

```text
data-bridge-light_default
```

Network names project aur network configuration se derive ho sakte hain.

Agar project name explicitly change karte hain, resource names bhi change ho sakte hain.

### 13.2 Service Name vs Container Name

```yaml
services:
  db:
    container_name: mysql-db
```

Yahan:

- `db` = Compose service name.
- `mysql-db` = Explicit container name.

Application-to-application communication ke liye service name `db` use karna preferred hai.

### 13.3 depends_on vs Healthcheck

`depends_on` startup dependency manage karta hai.

`healthcheck` service ki health determine karta hai.

Dono alag concepts hain.

```yaml
depends_on:
  db:
    condition: service_healthy
```

Is configuration ke liye database service mein healthcheck hona chahiye.

### 13.4 Container Started Does Not Mean Application Ready

Container process start ho sakta hai, lekin:

- Database initialize ho raha ho.
- Application server startup kar raha ho.
- External dependency unavailable ho.

Isliye production applications mein readiness aur retry logic important hai.

### 13.5 Volume Persistence Is Not Backup

Named volume data persist karta hai, lekin:

- Accidental deletion se protection guarantee nahi karta.
- Disk failure se protection nahi deta.
- Replication provide nahi karta.
- Backup ka replacement nahi hai.

Important databases ke liye separate backup strategy chahiye.

### 13.6 Environment Variables and Secrets

Learning examples mein passwords directly YAML mein dikhaye gaye hain.

Production mein plain-text credentials source control mein commit nahi karne chahiye.

Use appropriate secret-management approach, restricted `.env` files, ya Docker/Platform secrets.

### 13.7 container_name Trade-off

Explicit `container_name` debugging mein helpful ho sakta hai, lekin service scaling ko restrict karta hai.

Production-style Compose configuration mein generally service name aur Compose-generated container names use karna better hota hai.

---

## 14. Docker Compose vs Manual Docker Commands

| Feature | Manual Docker | Docker Compose |
|---|---|---|
| Container creation | Separate commands | YAML configuration |
| Image build | `docker build` | `build` property |
| Networking | Manually configure | Automatic default network |
| Volumes | Manually create/mount | YAML configuration |
| Environment variables | `-e` | `environment` |
| Dependencies | Manually manage | `depends_on` |
| Health checks | Container configuration | `healthcheck` |
| Application startup | Multiple commands | `docker compose up` |
| Application shutdown | Multiple commands | `docker compose down` |
| Reusability | Commands repeat karni padti hain | Configuration reuse hoti hai |
| Version control | Script maintain karna padta hai | YAML file commit kar sakte hain |

---

## 15. Practical Checklist

### Basic Compose

- [ ] Compose YAML file create karna.
- [ ] `services` define karna.
- [ ] Nginx image run karna.
- [ ] Port mapping configure karna.
- [ ] `docker compose up -d` execute karna.
- [ ] `docker compose down` execute karna.

### Multi-Container Setup

- [ ] Frontend service create karna.
- [ ] Backend service create karna.
- [ ] Shared network configure karna.
- [ ] Service-name based communication understand karna.
- [ ] Network inspect karna.

### Persistence

- [ ] Named volume create karna.
- [ ] MySQL container run karna.
- [ ] Database create karna.
- [ ] Container remove karna.
- [ ] Same volume ke saath container recreate karna.
- [ ] Database data verify karna.

### Build and Environment

- [ ] Dockerfile se image build karna.
- [ ] Compose mein `build.context` use karna.
- [ ] Environment variables configure karna.
- [ ] `docker compose up --build -d` use karna.
- [ ] Code changes ke baad rebuild verify karna.

### Complete Application

- [ ] Database service configure karna.
- [ ] Backend service configure karna.
- [ ] Frontend service configure karna.
- [ ] Custom bridge network configure karna.
- [ ] Named volume configure karna.
- [ ] Initialization SQL mount karna.
- [ ] Database healthcheck configure karna.
- [ ] `depends_on` conditions configure karna.
- [ ] Complete application start karna.
- [ ] Data persistence test karna.

---

## 16. Docker Compose Interview Questions

**Q1. What is Docker Compose?**

Docker Compose is a tool used to define and manage multi-container applications using a YAML configuration file.

**Q2. What is the purpose of the services section?**

It defines the individual application services such as frontend, backend, and database.

**Q3. What is the difference between image and build?**

- `image` specifies an existing image to use.
- `build` tells Compose to build an image using a Dockerfile and build context.

**Q4. What happens when we execute docker compose up -d?**

Compose resolves the configuration, creates required resources, creates or recreates containers as needed, and starts services in detached mode.

**Q5. What does docker compose down do?**

It stops and removes Compose-managed containers and networks. Named volumes are normally preserved unless `-v` is specified.

**Q6. Does Docker Compose create a network automatically?**

Yes. By default, Compose creates a project network and connects the services to it.

**Q7. How do containers communicate in Docker Compose?**

Services connected to the same Compose network can communicate using service names as DNS hostnames.

**Q8. What is the purpose of volumes in Compose?**

Volumes provide storage independent of a container's writable layer, allowing data to survive container replacement.

**Q9. What is depends_on?**

It defines service startup dependencies. With conditions such as `service_healthy`, it can wait for a dependency's healthcheck to pass.

**Q10. Does depends_on guarantee that an application is ready?**

Not by itself. The default startup dependency does not guarantee readiness. A healthcheck and suitable dependency condition are needed for health-based startup ordering.

**Q11. What is the purpose of healthcheck?**

It periodically executes a command to determine whether a containerized service is healthy.

**Q12. How do you rebuild an image through Docker Compose?**

```bash
docker compose up --build -d
```

**Q13. What is the difference between docker compose stop and down?**

- `stop` stops containers but keeps them.
- `down` stops and removes Compose-managed containers and networks.

**Q14. What happens to database data when a container is removed?**

If data is stored in a persistent named volume, it normally remains available even after container removal.

---

## 17. Quick Revision Cheat Sheet

```bash
# Start application
docker compose up -d

# Build and start
docker compose up --build -d

# Check services
docker compose ps

# View logs
docker compose logs

# Follow logs
docker compose logs -f

# Stop services
docker compose stop

# Start existing stopped services
docker compose start

# Restart services
docker compose restart

# Remove containers and networks
docker compose down

# Remove volumes too
docker compose down -v

# Validate configuration
docker compose config

# Build images
docker compose build

# Pull images
docker compose pull

# Execute command inside service
docker compose exec db bash
```

---

## 18. Final Mental Model

Docker Compose ka purpose sirf containers start karna nahi hai.

Ye poori application ki infrastructure configuration ko ek central YAML file mein define karne ka mechanism provide karta hai.

```text
              compose.yaml
                   |
                   v
          Docker Compose CLI
                   |
        +----------+----------+
        |          |          |
        v          v          v
     Frontend   Backend    Database
        |          |          |
        +----------+----------+
                   |
              Docker Network
                   |
                   v
             Named Volume
                   |
                   v
          Persistent Database Data
```

**Remember:**

- Dockerfile defines how to build an image.
- Docker Image is the packaged application environment.
- Container is the running instance.
- Docker Network enables container communication.
- Docker Volume provides persistent storage.
- Docker Compose manages multiple services together.

**One-line summary:**

Docker Compose allows us to define, configure, build, start, and manage a multi-container application using a single YAML configuration file.

---

## 19. Next Learning Checkpoint

Docker Compose fundamentals complete karne ke baad practical understanding verify karna important hai.

Next step mein hum apne Java Spring Boot + PostgreSQL application ke context mein Compose concepts apply kar sakte hain:

1. Spring Boot backend service.
2. PostgreSQL database service.
3. Backend Dockerfile build.
4. Environment-based DB configuration.
5. Persistent PostgreSQL volume.
6. Healthcheck and service dependency.
7. Complete application startup and shutdown.

Pehle Compose ke concepts aur YAML configuration par command rakhenge; implementation tabhi start karenge jab practical explicitly begin hoga.
