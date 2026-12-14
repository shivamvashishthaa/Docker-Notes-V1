# Dockerfile – Building Docker Images with Instructions

## 1. Dockerfile Ki Zarurat Kyun Padti Hai?

Maan lo tumhe ek software install karna hai jiske liye multiple steps follow karne hain.

Tumhare paas ek installation manual hai:

1. Operating system prepare karo.
2. Required software install karo.
3. Dependencies install karo.
4. Configuration files modify karo.
5. Application setup karo.
6. Application start karo.

Tumne manually saare steps follow kiye aur 1 hour baad application ready ho gayi.

Lekin jab application start ki, toh crash ho gayi.

Investigation ke baad pata chala ki ek important installation step miss ho gaya tha.

Ab agar same setup kisi doosri machine par karna ho, toh wahi manual steps dobara follow karne padenge.

Yahi problem Dockerfile solve karta hai.

Dockerfile mein hum installation aur configuration ke saare required steps instructions ke form mein define kar dete hain.

Isse image build karne ka process repeatable aur automated ho jaata hai.

---

## 2. Dockerfile Kya Hai?

Simple language mein:

**Dockerfile ek recipe hai jiska use Docker image create karne ke liye hota hai.**

Official concept ke according, Dockerfile ek text document hai jisme ordered instructions define hoti hain, jinhe Docker image build karte waqt execute karta hai.

Cooking analogy:

- Recipe = Dockerfile
- Ingredients = Base image, dependencies, application code
- Cooking process = Docker build
- Prepared dish = Docker image
- Dish serve karna = Container run karna

### Simple Example

Maan lo tum ek Node.js application run karna chahte ho.

Uske liye:
- Node.js install hona chahiye.
- Application files copy honi chahiye.
- Dependencies install honi chahiye.
- Application start honi chahiye.

Ye saare steps Dockerfile mein define kar sakte ho.

Ab har developer ko manually installation karne ki zarurat nahi hai.

Woh same Dockerfile se image build kar sakta hai.

---

## 3. Dockerfile Mein Kya Hota Hai?

Dockerfile mein instructions hoti hain jo Docker ko batati hain:

1. Kaunsi base image use karni hai.
2. Kaunse software aur dependencies install karne hain.
3. Application files kahan copy karni hain.
4. Working directory kya hogi.
5. Container start hone par kaunsa command execute hoga.

Example:

```dockerfile
FROM nginx:alpine

RUN apk add --no-cache curl

COPY index.html /usr/share/nginx/html/index.html

WORKDIR /usr/share/nginx/html

CMD ["nginx", "-g", "daemon off;"]
```

Is Dockerfile mein:

- `FROM` base image define karta hai.
- `RUN` build time par command execute karta hai.
- `COPY` application file image mein copy karta hai.
- `WORKDIR` working directory set karta hai.
- `CMD` container start hone par default command define karta hai.

In instructions ko hum aage detail mein samjhenge.

---

## 4. Dockerfile Ki Zarurat Kyun Hai?

Dockerfile se pehle traditional application setup mein kaafi manual work hota tha.

### Without Dockerfile

```text
Developer A
    |
    v
Manual Installation
    |
    v
Manual Configuration
    |
    v
Application Setup
    |
    v
Works on My Machine
    |
    v
Developer B
    |
    v
Different Environment
    |
    v
Application Failure
```

Problems:

- Installation steps manually follow karne padte hain.
- Koi step miss ho sakta hai.
- Different developers ka environment different ho sakta hai.
- Configuration inconsistencies aa sakti hain.
- Setup repeat karna time-consuming hota hai.

### With Dockerfile

```text
       Dockerfile
           |
           v
     Docker Build
           |
           v
      Docker Image
           |
           v
    Developer A Container
           |
           v
    Developer B Container
           |
           v
     Production Container
```

Ab sabhi environments same image use kar sakte hain.

### Dockerfile Ke Advantages

**1. Reproducibility**

Same instructions se consistent image build kar sakte hain.

**2. Automation**

Manual installation ki requirement reduce ho jaati hai.

**3. Version Control**

Dockerfile ko Git mein store karke changes track kar sakte hain.

**4. Consistency**

Development, QA aur production mein same image promote kar sakte hain.

**5. Team Collaboration**

Team ke members same build instructions use kar sakte hain.

**6. CI/CD Integration**

CI/CD pipeline automatically Dockerfile se image build kar sakti hai.

### Important Clarification

Same Docker image use karne se application environment consistency improve hoti hai, lekin external dependencies, environment variables, secrets, database availability aur runtime configuration ko bhi consistent manage karna zaroori hai.

---

## 5. Dockerfile Kaise Work Karta Hai?

Dockerfile ka workflow three major steps mein samjho.

### Step 1: Dockerfile Write Karna

Sabse pehle ek file create karte hain jiska naam generally `Dockerfile` hota hai.

Ismein define karte hain:

- Base image.
- Required dependencies.
- Application files.
- Configuration.
- Startup command.

### Step 2: Docker Image Build Karna

Command:

```bash
docker build -t my-app:v1 .
```

Docker:
- Dockerfile read karta hai.
- Build instructions execute karta hai.
- Required image layers create karta hai.
- Final Docker image generate karta hai.

### Step 3: Container Create Aur Run Karna

```bash
docker run -d --name my-app-container my-app:v1
```

Ab Docker image se container create aur start ho jaata hai.

### Complete Workflow

```text
        Dockerfile
             |
             v
        docker build
             |
             v
         Docker Image
             |
             v
         docker run
             |
             v
          Container
             |
             v
      Running Application
```

Yaad rakho:

- Dockerfile = Instructions
- Image = Built template
- Container = Image ka running instance

---

## 6. Basic Dockerfile Example

Ab ek simple Nginx Dockerfile samajhte hain.

```dockerfile
FROM nginx:alpine

RUN apk add --no-cache curl

COPY index.html /usr/share/nginx/html/index.html

WORKDIR /usr/share/nginx/html

CMD ["nginx", "-g", "daemon off;"]
```

### Instruction-by-Instruction Explanation

**1. FROM**

```dockerfile
FROM nginx:alpine
```

Base image define karta hai.

Yahan hum Nginx ki Alpine-based image use kar rahe hain.

**2. RUN**

```dockerfile
RUN apk add --no-cache curl
```

Image build hote waqt command execute karta hai.

Yahan Alpine Linux ke package manager `apk` se curl install ho raha hai.

**3. COPY**

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Build context se `index.html` file ko image ke andar copy karta hai.

**4. WORKDIR**

```dockerfile
WORKDIR /usr/share/nginx/html
```

Image ke subsequent instructions ke liye working directory set karta hai.

Agar directory exist nahi karti, toh Docker usse create kar sakta hai.

**5. CMD**

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

Container start hone par default command define karta hai.

Yahan Nginx foreground mein run hota hai, taaki container ka main process alive rahe.

---

## 7. Important Dockerfile Instructions

Is lesson mein ye five instructions introduce ki gayi hain.

### 7.1 FROM

Base image define karta hai.

```dockerfile
FROM ubuntu:24.04
```

Meaning: Ubuntu 24.04 ko base image ke roop mein use karo.

Generally Dockerfile mein `FROM` required hota hai. Special cases mein `FROM scratch` bhi use ho sakta hai.

### 7.2 RUN

Build time par commands execute karta hai.

```dockerfile
RUN apt-get update && apt-get install -y curl
```

Use cases:
- Software installation.
- Dependencies installation.
- Build tools execute karna.
- Filesystem configuration.

### 7.3 COPY

Build context se files ya directories image ke filesystem mein copy karta hai.

```dockerfile
COPY app.jar /app/app.jar
```

Yahan:
- Source = `app.jar`
- Destination = `/app/app.jar`

### 7.4 WORKDIR

Working directory set karta hai.

```dockerfile
WORKDIR /app
```

Ab subsequent relative paths generally `/app` ke relative resolve honge.

Example:

```dockerfile
WORKDIR /app
COPY app.jar .
```

Destination:

```text
/app/app.jar
```

### 7.5 CMD

Container start hone par default command ya arguments define karta hai.

```dockerfile
CMD ["java", "-jar", "app.jar"]
```

Agar `docker run` ke time command override nahi kiya, toh ye default command execute hogi.

---

## 8. RUN vs CMD – Important Difference

Ye dono instructions beginners aksar confuse karte hain.

| RUN | CMD |
|---|---|
| Image build time par execute hota hai | Container start time par execute hota hai |
| Image ke filesystem mein changes create kar sakta hai | Default runtime command define karta hai |
| Build instructions ka part hai | Container startup behaviour define karta hai |

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

CMD ["bash"]
```

Yahan:
- `RUN` build ke waqt curl install karega.
- `CMD` container start hone par Bash launch karega.

**Important:** `RUN` container startup par execute nahi hota. Ye image build process ka part hai.

---

## 9. Dockerfile Ka Real-World Development Workflow

Companies mein generally application developer Dockerfile create karta hai, kyunki developer ko application ki dependencies aur startup process ka knowledge hota hai.

Typical workflow:

```text
       Developer
           |
           v
    Application Code
           |
           v
       Dockerfile
           |
           v
       Git Commit
           |
           v
       CI Pipeline
           |
           v
       Docker Build
           |
           v
      Docker Image
           |
           v
      Image Registry
           |
           v
   Deployment Environment
           |
           v
        Container
```

### Example

Maan lo tumhari Spring Boot application hai.

Developer:
1. Java application develop karega.
2. Maven se JAR build karega.
3. Dockerfile create karega.
4. Docker image build karega.

CI/CD:
1. Source code checkout karega.
2. Tests execute karega.
3. Image build karega.
4. Image registry mein push karega.

Deployment:
1. Image registry se image pull karega.
2. Container create karega.
3. Application start karega.

### Dockerfile Companies Mein Kyun Important Hai?

- Build process standardized hota hai.
- Git se changes track hote hain.
- CI/CD automation possible hoti hai.
- Same image multiple environments mein promote ki ja sakti hai.
- Manual environment setup reduce hota hai.

---

## 10. Important Technical Clarifications

### 10.1 Dockerfile Image Create Karta Hai Ya Container?

Dockerfile directly container create nahi karta.

Correct flow:

```text
Dockerfile
    |
    v
Docker Image
    |
    v
Container
```

Image build karne ke liye `docker build` aur container create/run karne ke liye `docker run` use hota hai.

### 10.2 Kya Dockerfile Ki Har Instruction Ek Layer Create Karti Hai?

Har instruction ka apna layer behaviour nahi hota.

Commonly:
- `RUN`, `COPY`, `ADD` filesystem layers create kar sakte hain.
- `CMD`, `ENV`, `WORKDIR`, `EXPOSE` jaise instructions image configuration/metadata ko affect karte hain.

Modern BuildKit aur Docker image formats mein implementation details aur optimization behaviour vary kar sakta hai.

### 10.3 Kya Dockerfile Ka Naam Hamesha Dockerfile Hona Chahiye?

Default filename:

```text
Dockerfile
```

Lekin custom filename bhi use kar sakte ho:

```bash
docker build -f Dockerfile.dev -t my-app:dev .
```

### 10.4 Kya Dockerfile Instructions Strictly Manual Order Mein Execute Hoti Hain?

Dockerfile instructions generally order mein process hoti hain, lekin build cache ke karan unchanged steps dobara execute na bhi hon.

Agar kisi earlier instruction mein change hota hai, toh uske baad ke dependent build steps dobara execute ho sakte hain.

---

## 11. Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `docker build -t my-app:v1 .` | Dockerfile se image build karna |
| `docker build -f Dockerfile.dev -t my-app:dev .` | Custom Dockerfile se build karna |
| `docker images` | Local images list karna |
| `docker image inspect my-app:v1` | Image details inspect karna |
| `docker history my-app:v1` | Image history/layers inspect karna |
| `docker run -d my-app:v1` | Image se container run karna |
| `docker ps` | Running containers dekhna |
| `docker logs <container>` | Container logs dekhna |

### `docker build` Command Ko Samjho

```bash
docker build -t my-app:v1 .
```

| Part | Meaning |
|---|---|
| `docker build` | Image build command |
| `-t` | Image ko name/tag dena |
| `my-app` | Image name |
| `v1` | Image tag |
| `.` | Current directory as build context |

Build context important hai, kyunki Dockerfile ke `COPY` aur `ADD` instructions normally isi context ke andar available files ko access karte hain.

---

## 12. Practical Checklist – Next Hands-on

Next practical mein hum ek actual Dockerfile create karenge.

- [ ] Project directory create karna.
- [ ] `index.html` file create karna.
- [ ] Dockerfile create karna.
- [ ] `FROM` instruction use karna.
- [ ] `RUN` instruction execute karna.
- [ ] `COPY` se application file image mein copy karna.
- [ ] `WORKDIR` configure karna.
- [ ] `CMD` se application startup define karna.
- [ ] `docker build` execute karna.
- [ ] `docker images` se image verify karna.
- [ ] `docker run` se container start karna.
- [ ] Browser/curl se application test karna.
- [ ] Container logs inspect karna.

---

## 13. Interview Questions

**Q1. What is a Dockerfile?**

A Dockerfile is a text document containing instructions used to build a Docker image.

**Q2. Why do we use Dockerfiles?**

Dockerfiles automate image creation, improve reproducibility, standardize environments, and integrate with CI/CD pipelines.

**Q3. What is the difference between Dockerfile and Docker image?**

A Dockerfile contains build instructions, whereas a Docker image is the built artifact containing the application filesystem and runtime configuration.

**Q4. What is the difference between RUN and CMD?**

RUN executes commands during image building, whereas CMD defines the default command executed when a container starts.

**Q5. What is the purpose of FROM?**

FROM specifies the base image used to build a new image.

**Q6. What is the purpose of WORKDIR?**

WORKDIR sets the working directory for subsequent Dockerfile instructions and the default working directory for runtime processes unless overridden.

**Q7. What is the purpose of COPY?**

COPY copies files or directories from the build context into the image filesystem.

**Q8. Can we use multiple RUN instructions?**

Yes. Multiple RUN instructions are allowed, but combining related commands can reduce unnecessary image layers and improve build efficiency.

---

## 14. Final Mental Model

```text
        APPLICATION SOURCE CODE
                  |
                  |
              Dockerfile
                  |
         Build Instructions
                  |
                  v
             docker build
                  |
                  v
             DOCKER IMAGE
                  |
                  v
              docker run
                  |
                  v
               CONTAINER
                  |
                  v
         RUNNING APPLICATION
```

Yaad rakho:

- Dockerfile = Recipe / Instructions.
- Docker build = Recipe execute karke image banana.
- Docker image = Application ka packaged template.
- Docker run = Image se container create aur start karna.
- Dockerfile + Git = Version-controlled build process.
- CI/CD = Automated build and deployment workflow.

**One-line takeaway:** Dockerfile makes application environment creation automated, repeatable, and easier to maintain.
