# Docker Multi-Stage Builds – Optimize Docker Images

## 1. Introduction to Multi-Stage Dockerfile

Ab tak humne normal Dockerfile likhna seekha hai, jisme application ke liye base image select karte hain, dependencies install karte hain, source code copy karte hain aur application run karte hain.

Lekin ek problem hai:

Agar application ko build karne ke liye bahut saare tools chahiye, toh normal Dockerfile ki final image mein bhi unnecessary tools aur dependencies aa sakti hain.

Example:

- Java application ko build karne ke liye Maven chahiye.
- Node.js application ko dependencies install aur build karne ke liye npm chahiye.
- Go application ko compile karne ke liye Go compiler chahiye.
- React application ko production-ready static files mein convert karne ke liye Node.js chahiye.

Lekin application run karne ke liye har baar in sab tools ki zaroorat nahi hoti.

**Multi-stage Dockerfile isi problem ko solve karta hai.**

### What is a Multi-Stage Dockerfile?

Multi-stage Dockerfile ek technique hai jisme hum ek hi Dockerfile mein multiple `FROM` instructions use karte hain.

Har `FROM` instruction ek fresh build stage start karta hai.

Generally hum application ko do stages mein divide karte hain:

1. **Builder Stage:** Application ko compile karna, dependencies install karna aur build artifacts generate karna.
2. **Runtime Stage:** Sirf application run karne ke liye required files ko final image mein rakhna.

```dockerfile
# Stage 1: Builder
FROM node:18 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Stage 2: Runtime
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
```

Yahan:

- First `FROM` builder stage create karta hai.
- `AS builder` stage ko ek naam deta hai.
- Builder stage application build karta hai.
- Second `FROM` ek fresh runtime stage create karta hai.
- `COPY --from=builder` first stage se required files copy karta hai.
- Final image mein Nginx aur generated static files hi rahengi.

**Important:** Final image second stage se banti hai. Builder stage ke saare tools automatically final image mein include nahi hote.

---

## 2. Builder vs Runtime Stage

| Builder Stage | Runtime Stage |
|---|---|
| Application build karta hai | Application run karta hai |
| Compilers use kar sakta hai | Compiler generally required nahi |
| Maven, npm, Go compiler | JRE, Nginx, Alpine |
| Build dependencies | Runtime dependencies |
| Build artifacts generate karta hai | Required artifacts copy karta hai |

### Restaurant Analogy

Ek professional kitchen imagine karo.

**Preparation Area (Builder):**
- Ingredients prepare hote hain.
- Vegetables cut hote hain.
- Cooking tools use hote hain.
- Dish prepare hoti hai.

**Serving Area (Runtime):**
- Sirf final dish customer ko serve hoti hai.
- Knives, peelers aur bulky kitchen machines customer table par nahi laaye jaate.

Docker Multi-Stage Build bhi isi principle par kaam karta hai.

Builder stage mein application prepare hoti hai aur runtime stage mein sirf final required output rakha jaata hai.

---

## 3. Why Use Multi-Stage Docker Builds?

### 3.1 Smaller Image Size

Normal Dockerfile mein build tools aur unnecessary dependencies final image mein reh sakti hain.

Multi-stage build mein hum sirf required runtime files copy karte hain.

Result: Final image ka size significantly reduce ho sakta hai.

### 3.2 Better Security

Final image mein unnecessary tools, compilers aur development utilities nahi hoti.

Isse potential attack surface reduce hota hai.

### 3.3 Faster Image Pull and Deployment

Smaller images ko registry se pull karne mein generally kam time aur bandwidth lagti hai.

Isse deployment process improve ho sakta hai.

### 3.4 Build and Runtime Separation

Build environment aur production runtime environment alag rehte hain.

Isse Dockerfile maintain karna aur production image ko clean rakhna easier hota hai.

### 3.5 CI/CD Benefits

CI/CD pipeline mein smaller image ko registry mein push aur deployment environments mein pull karna generally faster hota hai.

**Note:** Multi-stage build automatically har build ko faster nahi banata. Build cache, dependencies, network aur build steps bhi performance affect karte hain.

---

## 4. Multi-Stage Dockerfile – Important Syntax

### FROM

New build stage start karta hai.

```dockerfile
FROM node:18
```

### AS

Build stage ko readable alias deta hai.

```dockerfile
FROM node:18 AS builder
```

Ab is stage ko `builder` naam se refer kar sakte hain.

### COPY --from

Ek stage se doosre stage mein files copy karta hai.

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

Iska meaning:

- Source stage: `builder`
- Source location: `/app/dist`
- Destination location: `/usr/share/nginx/html`

### Complete Flow

```text
             Dockerfile
                 |
                 v
        FROM node:18 AS builder
                 |
                 v
       Install dependencies
                 |
                 v
        Build application
                 |
                 v
       Generate build output
                 |
                 |
                 v
        FROM nginx:alpine
                 |
                 v
       COPY --from=builder
                 |
                 v
          Final Image
                 |
                 v
         Run Container
```

---

## 5. Python Application – Multi-Stage Example

### Application Overview

Simple Python application:

```python
# app.py

print("Hello from Python App")
```

### 5.1 Normal Dockerfile

```dockerfile
FROM python:3.9

WORKDIR /app

COPY . .

RUN pip install flask

CMD ["python", "app.py"]
```

Is Dockerfile mein:

1. Python base image use hoti hai.
2. Working directory `/app` set hoti hai.
3. Application files copy hoti hain.
4. Flask install hota hai.
5. Python application execute hoti hai.

Problem:

- Full Python image use ho rahi hai.
- Build aur runtime responsibilities separate nahi hain.
- Unnecessary files final image mein reh sakti hain.

### 5.2 Multi-Stage Dockerfile

```dockerfile
# Stage 1: Builder
FROM python:3.9 AS builder

WORKDIR /app

COPY app.py .

# Stage 2: Runtime
FROM python:3.9-slim

WORKDIR /app

COPY --from=builder /app/app.py .

CMD ["python", "app.py"]
```

Yahan:

- Builder stage mein application file prepare hoti hai.
- Runtime stage mein smaller Python image use hoti hai.
- `COPY --from=builder` application file ko runtime stage mein copy karta hai.
- Final image mein full Python build environment nahi aata.

### 5.3 Build Commands

Normal image:

```bash
docker build -t python-app .
```

Optimized image:

```bash
docker build -t python-app-2 .
```

Images compare karo:

```bash
docker images
```

### Example Result

| Image | Size |
|---|---:|
| Normal Python image | 1.12 GB |
| Multi-stage Python image | 55.6 MB |

Ye particular demonstration ke observed results hain. Actual size base image, application aur dependencies par depend karega.

### Important Clarification

Is example mein builder stage application file ko prepare/copy karta hai. Flask install nahi kiya gaya aur runtime stage bhi Python image use karta hai.

Agar application ko Flask ki zaroorat hai, toh Flask ko runtime image mein install ya copy karna hoga. Sirf source file copy karna sufficient nahi hoga.

---

## 6. Node.js Application – Multi-Stage Example

### Application Overview

Node.js application Express server run karti hai.

Files:

```text
node-app/
├── package.json
├── package-lock.json
├── app.js
└── Dockerfile
```

Example `app.js`:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello World from Node.js");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### 6.1 Normal Dockerfile

```dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

Problems:

- Full Node.js image use hoti hai.
- Development dependencies bhi install ho sakti hain.
- Build aur runtime separation nahi hai.
- Final image unnecessarily large ho sakti hai.

### 6.2 Multi-Stage Dockerfile

```dockerfile
# Stage 1: Builder
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY app.js .

# Stage 2: Runtime
FROM node:18-alpine AS runtime

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/app.js ./app.js
COPY --from=builder /app/package*.json ./

EXPOSE 3000

CMD ["node", "app.js"]
```

Explanation:

**Builder Stage:**

- Node.js Alpine image use hoti hai.
- Working directory `/app` set hoti hai.
- Package files copy hoti hain.
- `npm ci --omit=dev` production dependencies install karta hai.
- Application file copy hoti hai.

**Runtime Stage:**

- Fresh Node.js Alpine image start hoti hai.
- Builder stage se `node_modules` copy hote hain.
- Application file copy hoti hai.
- Node.js application start hoti hai.

### Build Commands

```bash
docker build -t node-app .
```

```bash
docker build -t node-app-2 .
```

```bash
docker images
```

### Example Result

| Image | Size |
|---|---:|
| Normal Node.js image | 1.1 GB |
| Multi-stage Node.js image | 128 MB |

Actual result dependencies aur base image version par depend karega.

**Important:** Agar Node.js application TypeScript ya kisi bundler se compile hoti hai, toh builder stage mein compilation command bhi chahiye aur runtime stage mein generated output copy karna hoga.

---

## 7. Java Maven Application – Multi-Stage Example

Ye example Java developers ke liye particularly important hai.

### Application Overview

Java application Maven use karke build hoti hai aur executable JAR generate karti hai.

Typical project structure:

```text
java-app/
├── pom.xml
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── Main.java
└── Dockerfile
```

Example Java class:

```java
package com.example;

public class Main {

    public static void main(String[] args) {
        System.out.println("Hello from Java");
    }
}
```

### 7.1 Normal Dockerfile

```dockerfile
FROM maven:3.9-eclipse-temurin-17

WORKDIR /app

COPY . .

RUN mvn clean package -DskipTests

CMD ["java", "-jar", "target/app.jar"]
```

Problems:

- Maven build tools final image mein bhi available hain.
- Application build aur runtime same stage mein ho rahe hain.
- Final image unnecessarily large ho sakti hai.

### 7.2 Multi-Stage Dockerfile

```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

COPY pom.xml .

COPY src ./src

RUN mvn clean package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

### Builder Stage

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS builder
```

Maven aur JDK wali image use hoti hai.

```dockerfile
WORKDIR /app
```

Working directory set hoti hai.

```dockerfile
COPY pom.xml .
COPY src ./src
```

Maven configuration aur source code copy hota hai.

```dockerfile
RUN mvn clean package -DskipTests
```

Application compile hoti hai aur executable JAR generate hoti hai.

### Runtime Stage

```dockerfile
FROM eclipse-temurin:17-jre
```

Runtime ke liye JRE image use hoti hai.

```dockerfile
WORKDIR /app
```

Working directory set hoti hai.

```dockerfile
COPY --from=builder /app/target/*.jar app.jar
```

Builder stage se generated JAR copy hoti hai.

```dockerfile
EXPOSE 8080
```

Application ka intended port document hota hai.

```dockerfile
CMD ["java", "-jar", "app.jar"]
```

Application start hoti hai.

### Build Commands

```bash
docker build -t java-app .
```

```bash
docker build -t java-app-2 .
```

```bash
docker images
```

### Example Result

| Image | Size |
|---|---:|
| Normal Java image | 535 MB |
| Multi-stage Java image | 289 MB |

### Java Developer ke liye Key Takeaways

- Maven build stage mein use hota hai.
- JAR runtime stage mein execute hoti hai.
- Production image mein Maven ki zaroorat nahi hoti.
- Runtime image mein JRE sufficient ho sakta hai, provided application ko sirf Java runtime capabilities chahiye.

**Important:** `-DskipTests` test execution skip karta hai. Production CI/CD pipeline mein tests ko separate stage/job mein execute karna chahiye; blindly tests skip nahi karne chahiye.

---

## 8. React Application – Multi-Stage Example

### Application Overview

React application ko production mein generally development server ke through serve nahi karte.

Production build generate karke static files ko Nginx jaise web server se serve kar sakte hain.

### 8.1 Normal Dockerfile

```dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

CMD ["npm", "start"]
```

Problems:

- Full Node.js image use hoti hai.
- Production ke liye development server use ho sakta hai.
- Development dependencies final image mein reh sakti hain.
- Build aur runtime separate nahi hain.

### 8.2 Multi-Stage Dockerfile

```dockerfile
# Stage 1: Build React Application
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Serve Static Files
FROM nginx:alpine AS runtime

COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Builder Stage

- Node.js Alpine image use hoti hai.
- Dependencies install hoti hain.
- React source code copy hota hai.
- `npm run build` production static files generate karta hai.

### Runtime Stage

- Lightweight Nginx Alpine image use hoti hai.
- Builder stage se generated static files copy hoti hain.
- Nginx port 80 par application serve karta hai.

### Important React Note

Different React tooling alag output directories use kar sakti hai:

| Tool | Common Build Output |
|---|---|
| Create React App | `build/` |
| Vite | `dist/` |

Agar Vite use kar rahe ho, toh COPY command aise hogi:

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

### Build Commands

```bash
docker build -t react-app .
```

```bash
docker build -t react-app-2 .
```

```bash
docker images
```

### Example Result

| Image | Size |
|---|---:|
| Normal React image | 1.34 GB |
| Multi-stage React image | 62.7 MB |

Ek aur important point: demonstration mein optimized image ka expected size approximately 6.7 MB mention hua tha, lekin final displayed result 62.7 MB tha. Comparison ke liye actual displayed result 62.7 MB use karna chahiye.

---

## 9. Go Application – Multi-Stage Example

### Application Overview

Go application compile hokar executable binary generate karti hai.

Example `main.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello from Go")
}
```

### 9.1 Normal Dockerfile

```dockerfile
FROM golang:1.23

WORKDIR /app

COPY . .

RUN go build -o app .

CMD ["./app"]
```

Problems:

- Full Go image use hoti hai.
- Go compiler final image mein bhi available rehta hai.
- Runtime ke liye compiler ki zaroorat nahi hoti.
- Final image large ho sakti hai.

### 9.2 Multi-Stage Dockerfile

```dockerfile
# Stage 1: Build
FROM golang:1.23-alpine AS builder

WORKDIR /app

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -o app .

# Stage 2: Runtime
FROM alpine:3.21

WORKDIR /app

COPY --from=builder /app/app ./app

CMD ["./app"]
```

### Builder Stage

- Go image use hoti hai.
- Source code copy hota hai.
- `go build` executable binary generate karta hai.

### Runtime Stage

- Lightweight Alpine image use hoti hai.
- Sirf compiled binary copy hoti hai.
- Go compiler final image mein nahi aata.

### Build Commands

```bash
docker build -t go-app .
```

```bash
docker build -t go-app-2 .
```

```bash
docker images
```

### Example Result

| Image | Size |
|---|---:|
| Normal Go image | 849 MB |
| Multi-stage Go image | 10.6 MB |

**Important:** `CGO_ENABLED=0` pure Go binary ke liye useful hai. Agar application C libraries ya CGO par depend karti hai, toh runtime image mein required shared libraries bhi chahiye ho sakti hain. Alpine aur minimal runtime image select karte waqt compatibility verify karni zaroori hai.

---

## 10. All Five Applications – Image Size Comparison

Demonstration mein observe kiye gaye image sizes:

| Application | Normal Image | Optimized Image |
|---|---:|---:|
| Python | 1.12 GB | 55.6 MB |
| Node.js | 1.1 GB | 128 MB |
| Java Maven | 535 MB | 289 MB |
| React | 1.34 GB | 62.7 MB |
| Go | 849 MB | 10.6 MB |

Ye fixed Docker image sizes nahi hain. Ye particular examples ke observed outputs hain.

Image size depend karta hai:

- Base image
- Application dependencies
- Runtime libraries
- Build configuration
- Generated artifacts
- Architecture and platform

---

## 11. Important Technical Clarifications

### 11.1 Multiple FROM Means Multiple Stages

Har `FROM` ek new stage start karta hai.

```dockerfile
FROM node:18 AS builder

# Builder instructions

FROM nginx:alpine AS runtime

# Runtime instructions
```

Second stage automatically first stage ki files inherit nahi karta.

Required files explicitly copy karni padti hain:

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

### 11.2 Final Image Last Stage Se Banti Hai

Normal build mein final image Dockerfile ke last stage se banti hai.

Builder stage ke tools final image mein tabhi aayenge jab hum unhe explicitly copy karein ya final stage unhe independently install kare.

### 11.3 Multi-Stage Does Not Automatically Reduce Every Layer

Multi-stage builds ka main benefit final image se unnecessary build dependencies exclude karna hai.

Ye zaroori nahi ki har case mein total Dockerfile layers ya build time kam ho.

### 11.4 Build Cache Still Matters

Docker build cache multi-stage builds mein bhi kaam karta hai.

Dependencies ke liye package files pehle copy karna useful hota hai:

```dockerfile
COPY package*.json ./

RUN npm ci

COPY . .
```

Isse source code change hone par dependency installation layer reuse ho sakti hai, agar uske inputs unchanged hain.

### 11.5 Build Stage Ko Explicitly Select Kar Sakte Hain

Agar Dockerfile mein `builder` stage hai, toh us stage tak build karne ke liye:

```bash
docker build --target builder -t my-app-builder .
```

Final runtime stage build karne ke liye:

```bash
docker build -t my-app .
```

---

## 12. Common Mistakes

| Mistake | Problem | Solution |
|---|---|---|
| `AS builder` define nahi karna | Stage reference confusing ho sakta hai | Meaningful alias use karo |
| Wrong source path | COPY fail ho sakta hai | Build artifact path verify karo |
| Runtime dependencies copy nahi karna | Application start fail hogi | Required dependencies include karo |
| Wrong React output directory | Nginx ko files nahi milengi | `build/` vs `dist/` verify karo |
| Build tools runtime mein rakhna | Image unnecessarily large | Separate runtime stage use karo |
| Incompatible Alpine libraries | Application crash ho sakti hai | Runtime compatibility test karo |
| Tests blindly skip karna | Defects production tak ja sakte hain | CI pipeline mein tests execute karo |

---

## 13. Practical Checklist

- [ ] Normal Dockerfile aur Multi-Stage Dockerfile ka difference samajhna.
- [ ] Multiple `FROM` instructions identify karna.
- [ ] `AS` keyword ka purpose samajhna.
- [ ] `COPY --from` ka syntax samajhna.
- [ ] Builder aur Runtime stages identify karna.
- [ ] Python example build karna.
- [ ] Node.js example build karna.
- [ ] Java Maven example build karna.
- [ ] React example build karna.
- [ ] Go example build karna.
- [ ] `docker images` se image sizes compare karna.
- [ ] Final container ko run karke application verify karna.

---

## 14. Docker Multi-Stage Build Cheat Sheet

| Command / Syntax | Purpose |
|---|---|
| `FROM image` | New stage start |
| `FROM image AS builder` | Named build stage |
| `COPY --from=builder` | Another stage se files copy |
| `docker build -t app .` | Image build |
| `docker build --target builder -t app-builder .` | Specific stage build |
| `docker images` | Local images aur sizes check |
| `docker run --rm app` | Temporary container run |

---

## 15. Interview Questions and Answers

### Q1. What is a Multi-Stage Docker Build?

A multi-stage Docker build allows us to use multiple `FROM` instructions in a single Dockerfile. It separates the build environment from the runtime environment and helps create smaller and cleaner production images.

### Q2. Why do we use multi-stage builds?

We use multi-stage builds to exclude unnecessary build tools and dependencies from the final image, reduce image size, and minimize the attack surface.

### Q3. What is the purpose of `AS builder`?

It assigns a name to a build stage so that we can reference it later using `COPY --from=builder`.

### Q4. What does `COPY --from` do?

It copies files from a previous build stage or another image into the current stage.

### Q5. Why do we use Maven in the builder stage and JRE in the runtime stage?

Maven is required to compile and package a Java application. Once the executable JAR is generated, we generally need only a compatible Java runtime to execute it.

### Q6. Does the final image contain all builder-stage dependencies?

No. The final image contains the final stage and only the files or dependencies explicitly included in that stage.

### Q7. Can we use multiple build stages?

Yes. We can use multiple stages for compiling, testing, packaging and creating the final runtime image.

### Q8. Does multi-stage build always make Docker builds faster?

No. It primarily helps optimize the final image. Actual build speed depends on caching, dependency downloads, build steps and available resources.

---

## 16. Final Mental Model

```text
             Source Code
                  |
                  v
            Builder Stage
                  |
          Install Dependencies
                  |
             Compile Code
                  |
          Generate Artifacts
                  |
                  v
            Runtime Stage
                  |
       Copy Required Artifacts
                  |
       Exclude Build Dependencies
                  |
                  v
             Final Image
                  |
                  v
            Run Container
```

**Remember:**

- Builder stage = Application prepare/build karna.
- Runtime stage = Application execute karna.
- `AS` = Stage ko naam dena.
- `COPY --from` = Previous stage se required files copy karna.
- Final image = Runtime stage se generate hone wali image.

**Golden Rule:**

> Build your application with everything you need, but run it with only what it needs.

