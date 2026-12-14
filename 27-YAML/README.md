# YAML Fundamentals – Docker Compose Se Pehle YAML Samjho

## 1. Introduction – What is YAML?

YAML ek human-readable data serialization format hai, jiska use structured data aur configuration define karne ke liye hota hai.

YAML ka commonly used expanded form hai:

**YAML Ain't Markup Language**

YAML ka main purpose data ko simple aur readable format mein represent karna hai, jise humans aur machines dono understand kar sakein.

DevOps ecosystem mein YAML ka bahut use hota hai.

Examples:

| Technology | YAML ka use |
|---|---|
| Docker Compose | Application services configure karna |
| Kubernetes | Deployment, Service, ConfigMap manifests |
| Jenkins | Jenkins Pipeline configuration |
| GitHub Actions | CI/CD workflows |
| Ansible | Playbooks aur configuration |

### Docker Compose mein YAML

Docker Compose configuration generally `compose.yaml` ya `docker-compose.yaml` file mein likhi jaati hai.

Example:

```yaml
services:
  frontend:
    image: nginx

  backend:
    image: node
```

Is file mein hum define kar rahe hain:

- Ek `frontend` service.
- Ek `backend` service.
- Frontend ke liye Nginx image.
- Backend ke liye Node image.

Docker Compose isi configuration ko read karke application services manage karta hai.

---

## 2. YAML vs JSON

JSON aur YAML dono structured data represent karne ke formats hain.

### JSON Example

```json
{
  "app": {
    "name": "MiniShop",
    "port": 8080,
    "environment": "production"
  }
}
```

### YAML Example

```yaml
app:
  name: MiniShop
  port: 8080
  environment: production
```

### Difference

| Feature | JSON | YAML |
|---|---|---|
| Curly braces | Generally required for objects | Generally not required |
| Quotes | Strings generally use quotes | Many strings can be unquoted |
| Indentation | Mainly readability | Defines structure |
| Comments | No native comment syntax | `#` |
| Readability | Can become cluttered in large files | Often cleaner for configuration |
| Data representation | Objects and arrays | Maps, sequences and scalar values |

### YAML ka advantage

YAML mein unnecessary brackets aur commas kam hote hain.

Isliye large configuration files ko read aur maintain karna comparatively easier ho sakta hai.

**Remember:** YAML JSON se universally better nahi hai. Dono ke apne use cases hain. Docker Compose mein YAML preferred configuration format hai.

---

## 3. YAML ke 3 Golden Rules

YAML likhte waqt ye teen rules hamesha yaad rakhna.

### Rule 1: Spaces use karo, Tabs nahi

YAML indentation ke liye spaces use karta hai.

Incorrect:

```yaml
services:
	frontend:
	  image: nginx
```

Yahan indentation ke liye tab character use hua hai.

Correct:

```yaml
services:
  frontend:
    image: nginx
```

Recommended practice:

- Spaces use karo.
- Tabs avoid karo.
- Ek file mein consistent indentation rakho.
- Generally 2 spaces per nesting level use karna convenient hai.

### Rule 2: Indentation matters

YAML mein indentation sirf formatting nahi hai. Ye data ki hierarchy define karti hai.

Example:

```yaml
services:
  frontend:
    image: nginx
    ports:
      - "8080:80"
```

Iska structure:

```text
services
  |
  └── frontend
        |
        ├── image
        |
        └── ports
              |
              └── "8080:80"
```

Meaning:

- `services` parent key hai.
- `frontend`, services ke andar hai.
- `image` aur `ports`, frontend service ke andar hain.

Agar indentation change kar doge toh structure bhi change ho sakta hai.

### Rule 3: Key-value format

YAML mein data commonly key-value format mein define hota hai.

Syntax:

```yaml
key: value
```

Example:

```yaml
app: MiniShop
port: 8080
environment: production
```

Colon ke baad space hona chahiye.

Correct:

```yaml
port: 8080
```

Incorrect:

```yaml
port:8080
```

**Golden Rule:** Colon ke baad space aur correct indentation maintain karo.

---

## 4. YAML Data Types

YAML common data types ko automatically interpret kar sakta hai.

### 4.1 String

Text values represent karne ke liye:

```yaml
name: MiniShop
environment: production
```

Quotes bhi use kar sakte hain:

```yaml
name: "MiniShop"
environment: "production"
```

### 4.2 Integer

Whole numbers:

```yaml
port: 8080
replicas: 3
```

### 4.3 Float

Decimal numbers:

```yaml
cpu: 1.5
memory: 2.5
```

### 4.4 Boolean

True/false values:

```yaml
enabled: true
debug: false
```

### 4.5 Null

Empty ya absent value represent karne ke liye:

```yaml
value: null
```

Ya:

```yaml
value: ~
```

### Important: Quotes ka use

Docker Compose mein ports define karte waqt strings ke roop mein quotes use karna recommended hai.

```yaml
services:
  backend:
    ports:
      - "8080:8080"
```

Reason:

`8080:8080` ek port mapping string hai, numerical calculation nahi.

Quotes lagane se intended string representation clear rehti hai.

### YAML boolean clarification

YAML 1.2 mein `true` aur `false` standard boolean values hain.

Configuration mein ambiguity avoid karne ke liye boolean values ke liye `true` aur `false` hi use karo.

---

## 5. YAML Lists

List ka matlab hai ek key ke andar multiple values store karna.

YAML mein list items `-` (hyphen) se start hote hain.

Syntax:

```yaml
key:
  - value1
  - value2
  - value3
```

Example:

```yaml
skills:
  - Java
  - Spring Boot
  - Docker
  - Kubernetes
```

Yahan `skills` ek list hai jisme four items hain.

### Docker Compose mein Lists

Ports:

```yaml
services:
  frontend:
    image: nginx
    ports:
      - "8080:80"
      - "8081:81"
```

Environment variables:

```yaml
services:
  backend:
    image: my-backend
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - SERVER_PORT=8080
```

Volumes:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - postgres-data:/var/lib/postgresql/data
```

### List syntax yaad rakho

```yaml
ports:
  - "8080:80"
  - "8081:81"
```

- `ports` key hai.
- Har `-` ek list item represent karta hai.
- Har item ke baad ek space hota hai.

---

## 6. YAML Maps

Map ka matlab hai key-value pairs ka collection.

Example:

```yaml
person:
  name: Rahul
  age: 28
  city: Noida
```

Yahan:

- `person` parent map hai.
- `name`, `age` aur `city` uske child keys hain.

### Docker Compose mein Maps

```yaml
services:
  frontend:
    image: nginx
    restart: always
```

Yahan:

- `services` ek map hai.
- `frontend` service ka naam hai.
- `image` aur `restart` frontend service ki configuration hain.

### Map aur List ka difference

Map:

```yaml
person:
  name: Rahul
  age: 28
```

List:

```yaml
skills:
  - Java
  - Docker
  - Kubernetes
```

Map mein key-value pairs hote hain.

List mein multiple ordered items hote hain.

---

## 7. Nesting – YAML ka Most Important Concept

Nesting ka matlab hai ek structure ke andar doosra structure define karna.

Example:

```yaml
company:
  name: ABC
  employees:
    developer:
      name: Rahul
      skills:
        - Java
        - Spring Boot
```

Hierarchy:

```text
company
  |
  ├── name
  |
  └── employees
        |
        └── developer
              |
              ├── name
              |
              └── skills
                    |
                    ├── Java
                    └── Spring Boot
```

Docker Compose bhi isi concept par kaam karta hai.

### Docker Compose example

```yaml
services:
  backend:
    image: spring-boot-app
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: production
```

Hierarchy:

```text
services
  |
  └── backend
        |
        ├── image
        |
        ├── ports
        |     |
        |     └── "8080:8080"
        |
        └── environment
              |
              └── SPRING_PROFILES_ACTIVE
```

**Mental Model:** YAML ko tree structure ki tarah read karo. Parent ke andar child aur child ke andar further child ho sakta hai.

---

## 8. YAML Comments

Comments ka use configuration ko document karne ke liye hota hai.

YAML mein comments `#` se start hote hain.

Example:

```yaml
# Application services
services:

  # Frontend service
  frontend:
    image: nginx

  # Backend service
  backend:
    image: spring-boot-app
```

Comments YAML parser ignore karta hai.

### Inline comment

```yaml
replicas: 3  # Number of application instances
```

### Comments ke benefits

- Configuration samajhna easier hota hai.
- Team members ko context milta hai.
- Future maintenance easy hoti hai.
- Complex settings ka purpose document kar sakte hain.

---

## 9. YAML Strings and Quotes

YAML mein many simple strings bina quotes ke likhi ja sakti hain.

Example:

```yaml
application: MiniShop
environment: production
```

Quotes bhi valid hain:

```yaml
application: "MiniShop"
environment: "production"
```

### Single quotes

```yaml
message: 'Welcome to Docker Compose'
```

### Double quotes

```yaml
message: "Welcome to Docker Compose"
```

Double quotes escape sequences support karti hain, jaise newline `\n`.

### Docker Compose mein ports quotes ke saath

```yaml
services:
  backend:
    ports:
      - "8080:8080"
```

### Kab quotes important hain?

Jab value mein special characters hon ya parser value ko kisi aur data type ke roop mein interpret kar sakta ho.

Examples:

```yaml
version: "1.0"
port_mapping: "8080:8080"
release: "2026-12-14"
```

**Best Practice:** Jab value ka intended meaning string ho aur ambiguity ho sakti ho, quotes use karo.

---

## 10. Multi-line Strings

Kabhi-kabhi YAML mein multiple lines ka text ya script define karna hota hai.

Iske liye `|` aur `>` block scalar indicators use kiye ja sakte hain.

### 10.1 Pipe `|` – Preserve Newlines

Example:

```yaml
script: |
  echo "Starting application"
  mkdir -p logs
  echo "Application started"
```

Pipe block ke andar newlines preserve karta hai.

### Docker Compose example

```yaml
services:
  backend:
    image: ubuntu:24.04
    command: |
      sh -c '
      echo "Starting application"
      mkdir -p /app/logs
      echo "Application ready"
      '
```

Yahan `command` ek multiline string hai.

### 10.2 Greater Than `>` – Fold Lines

Example:

```yaml
description: >
  This is a Docker Compose
  learning project for
  understanding YAML.
```

Folded block mein normal line breaks generally spaces mein convert ho jaate hain.

Conceptually result:

```text
This is a Docker Compose learning project for understanding YAML.
```

### Difference

| Symbol | Behavior |
|---|---|
| `|` | Newlines preserve karta hai |
| `>` | Normal line breaks fold karke spaces bana deta hai |

---

## 11. Environment Variables in YAML

Docker Compose mein environment variables define karne ke do common styles hain.

### 11.1 Map Style

```yaml
services:
  backend:
    image: spring-boot-app
    environment:
      SPRING_PROFILES_ACTIVE: production
      SERVER_PORT: "8080"
      LOGGING_LEVEL_ROOT: INFO
```

Yahan environment variables key-value format mein hain.

### 11.2 List Style

```yaml
services:
  backend:
    image: spring-boot-app
    environment:
      - SPRING_PROFILES_ACTIVE=production
      - SERVER_PORT=8080
      - LOGGING_LEVEL_ROOT=INFO
```

Yahan environment variables list format mein hain.

### Dono mein difference

| Feature | Map Style | List Style |
|---|---|---|
| Format | `KEY: VALUE` | `KEY=VALUE` |
| YAML structure | Map | List |
| Readability | Key-value clearly separated | Compact |
| Valid in Compose | Yes | Yes |

Dono formats Docker Compose mein valid hain.

**Team Practice:** Ek project mein consistent format follow karo.

### Sensitive information

Passwords aur API keys ko YAML file mein hardcode nahi karna chahiye, especially jab file Git mein commit hoti ho.

Environment variables ke liye `.env` file aur sensitive credentials ke liye suitable secrets management use karo.

---

## 12. Common YAML Mistakes

### Mistake 1: Tabs use karna

Incorrect:

```yaml
services:
	backend:
	  image: nginx
```

Correct:

```yaml
services:
  backend:
    image: nginx
```

### Mistake 2: Incorrect indentation

Incorrect:

```yaml
services:
  backend:
  image: nginx
```

Correct:

```yaml
services:
  backend:
    image: nginx
```

### Mistake 3: Colon ke baad space miss karna

Incorrect:

```yaml
image:nginx
```

Correct:

```yaml
image: nginx
```

### Mistake 4: List aur Map ko incorrectly mix karna

Incorrect:

```yaml
ports:
  "8080:80"
  - "8081:81"
```

Correct:

```yaml
ports:
  - "8080:80"
  - "8081:81"
```

### Mistake 5: Incorrect nesting

Incorrect:

```yaml
services:
  backend:
    image: spring-boot-app
  ports:
    - "8080:8080"
```

Yahan `ports` backend ke andar nahi hai.

Correct:

```yaml
services:
  backend:
    image: spring-boot-app
    ports:
      - "8080:8080"
```

### Mistake 6: String ko incorrect type mein interpret hone dena

Example:

```yaml
release_date: 2026-12-14
```

Parser schema aur YAML version ke hisaab se date-like values ko specially interpret kar sakta hai.

Agar string chahiye:

```yaml
release_date: "2026-12-14"
```

---

## 13. Real-World Example – Person Profile

Ab ek simple example se Maps, Lists aur Nesting ko combine karte hain.

```yaml
person:
  name: Rahul
  age: 28
  city: Noida

  skills:
    - Java
    - Spring Boot
    - Docker
    - Kubernetes

  experience:
    company: ABC Technologies
    years: 4
```

Is structure ko samjho:

- `person` main parent key hai.
- `name`, `age`, `city` uske child keys hain.
- `skills` ek list hai.
- `experience` ek nested map hai.
- `company` aur `years`, experience ke child keys hain.

Yahi concepts Docker Compose mein apply honge.

---

## 14. Real Docker Compose File – YAML Concepts Applied

Example:

```yaml
services:

  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"

  backend:
    image: node:22-alpine
    ports:
      - "3000:3000"

    environment:
      NODE_ENV: production
      PORT: "3000"
```

### Structure explanation

**1. services**

```yaml
services:
```

Application ke containers/services define karne ke liye.

**2. frontend**

```yaml
frontend:
  image: nginx:alpine
```

Frontend service Nginx image use karegi.

**3. ports**

```yaml
ports:
  - "8080:80"
```

Host port 8080 ko container port 80 se map karega.

**4. backend**

```yaml
backend:
  image: node:22-alpine
```

Backend service Node image use karegi.

**5. environment**

```yaml
environment:
  NODE_ENV: production
  PORT: "3000"
```

Backend container ke environment variables define karega.

### Important

Ye ek YAML structure demonstration hai. Ismein actual frontend-backend application code, networking requirements aur application configuration verify nahi ki gayi hai.

---

## 15. YAML Validation

Docker Compose file banane ke baad configuration validate karne ke liye:

```bash
docker compose config
```

Is command ka purpose:

- YAML syntax parse karna.
- Compose configuration validate karna.
- Environment variable interpolation resolve karna.
- Normalized Compose configuration display karna.

Agar file ka naam custom hai:

```bash
docker compose -f my-compose.yaml config
```

Ye command containers start nahi karti. Sirf configuration validate aur render karti hai.

**Important Security Note:** `docker compose config` ka output interpolated environment values show kar sakta hai. Output share karne se pehle secrets redact karna.

---

## 16. Practical Checklist

- [ ] YAML ka purpose samajh liya.
- [ ] YAML aur JSON ka difference samajh liya.
- [ ] Spaces aur tabs ka difference samajh liya.
- [ ] Key-value syntax samajh li.
- [ ] YAML data types samajh liye.
- [ ] Lists create karna seekh liya.
- [ ] Maps create karna seekh liya.
- [ ] Nesting aur indentation samajh li.
- [ ] Comments likhna seekh liya.
- [ ] Single aur double quotes samajh liye.
- [ ] Multi-line strings `|` aur `>` samajh li.
- [ ] Environment variables ke dono formats samajh liye.
- [ ] Docker Compose YAML structure read kar li.
- [ ] `docker compose config` ka purpose samajh liya.

---

## 17. Interview Questions

**Q1. What is YAML?**

YAML is a human-readable data serialization format commonly used for configuration files and structured data representation.

**Q2. Why is YAML used in Docker Compose?**

Docker Compose uses YAML to define application services, images, ports, volumes, networks, environment variables and other configurations in a structured format.

**Q3. Why is indentation important in YAML?**

Indentation defines the hierarchical relationship between keys and values. Incorrect indentation can change the structure or make the YAML invalid.

**Q4. What is the difference between a YAML list and a map?**

A map contains key-value pairs, whereas a list contains an ordered collection of items.

**Q5. How do you define a list in YAML?**

A list is generally defined using a hyphen followed by a space.

```yaml
skills:
  - Java
  - Docker
```

**Q6. How do you write comments in YAML?**

Comments start with the `#` symbol.

**Q7. What is the difference between `|` and `>` in YAML?**

`|` preserves line breaks in a block scalar, whereas `>` generally folds ordinary line breaks into spaces.

**Q8. What are the two ways to define environment variables in Docker Compose?**

Map style:

```yaml
environment:
  APP_ENV: production
```

List style:

```yaml
environment:
  - APP_ENV=production
```

**Q9. How can you validate a Docker Compose YAML file?**

Use:

```bash
docker compose config
```

**Q10. Does YAML require exactly two spaces for indentation?**

No. YAML requires consistent and valid indentation. Two spaces per nesting level is a common convention, not a universal syntax requirement.

---

## 18. Final Cheat Sheet

| YAML Concept | Syntax |
|---|---|
| Key-value | `name: Rahul` |
| String | `name: "Rahul"` |
| Integer | `age: 28` |
| Boolean | `enabled: true` |
| Null | `value: null` |
| List | `- Java` |
| Map | `person: name: Rahul` (nested on separate lines) |
| Comment | `# Comment` |
| Multi-line preserve | `script: |` |
| Multi-line folded | `description: >` |
| Map environment | `APP_ENV: production` |
| List environment | `- APP_ENV=production` |

### Final Mental Model

```text
YAML
 |
 ├── Key-Value
 |
 ├── Data Types
 |
 ├── Lists
 |
 ├── Maps
 |
 ├── Nesting
 |
 ├── Comments
 |
 └── Multi-line Strings
          |
          v
    Docker Compose
          |
          v
    Application Services
```

**Final takeaway:**

Docker Compose koi completely different configuration language nahi hai. Ye YAML ka use karke containers aur unki configuration ko structured way mein define karta hai.

Agar tum Maps, Lists aur Nesting ko clearly samajh gaye, toh Docker Compose file read aur write karna kaafi easier ho jayega.

---

## Next Topic – Docker Compose Practical

Next lesson mein YAML concepts ko actual application par apply karenge:

1. `compose.yaml` create karna.
2. Frontend service define karna.
3. Backend service define karna.
4. Database service define karna.
5. Ports, environment variables aur volumes configure karna.
6. `docker compose up` se application start karna.
7. `docker compose down` se services stop aur remove karna.

**Learning checkpoint:** YAML ki foundation complete. Ab actual Docker Compose configuration aur multi-container application orchestration ki taraf badhenge.
