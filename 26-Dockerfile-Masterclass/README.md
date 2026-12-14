# Dockerfile Instructions – Hands-on Guide

## 1. Introduction

Dockerfile ek text file hoti hai jisme hum instructions define karte hain. Docker in instructions ko execute karke Docker Image build karta hai.

Dockerfile ka naam conventionally `Dockerfile` hota hai, jisme uppercase `D` hota hai aur koi extension nahi hota.

Example:

```text
Dockerfile
```

Dockerfile mein hum comments bhi likh sakte hain:

```dockerfile
# This is a comment
FROM ubuntu:24.04
```

Comments `#` se start hote hain. Inka purpose Dockerfile ko readable aur maintainable banana hai.

### Basic Dockerfile structure

```dockerfile
# Base image
FROM ubuntu:24.04

# Install required packages
RUN apt-get update
RUN apt-get install -y nginx
```

Dockerfile ke andar instructions hoti hain. Har instruction ka apna purpose hota hai.

---

## 2. FROM – Define Base Image

`FROM` Dockerfile ki sabse important instructions mein se ek hai.

Iska purpose base image define karna hai, jiske upar hum apni custom image build karenge.

Syntax:

```dockerfile
FROM <image>:<tag>
```

Example:

```dockerfile
FROM ubuntu:24.04
```

Iska matlab:

- Ubuntu 24.04 ko base image ke roop mein use karo.
- Iske upar additional instructions execute karo.
- Final image mein base image ka filesystem aur hamare changes honge.

Other examples:

```dockerfile
FROM nginx:alpine
FROM python:3.12-slim
FROM eclipse-temurin:21-jre
```

### Docker image build karna

```bash
docker build -t app .
```

Command explanation:

| Part | Meaning |
|---|---|
| `docker build` | Docker image build karta hai |
| `-t app` | Image ko `app` naam ka tag deta hai |
| `.` | Current directory ko build context banata hai |

Image check karne ke liye:

```bash
docker images
```

Image size inspect karne ke liye:

```bash
docker image ls
```

**Important:** Base image ka selection image size, security, compatibility aur runtime dependencies ko affect karta hai.

Production mein unnecessarily large base image use karne se bachna chahiye.

---

## 3. RUN – Execute Commands During Image Build

`RUN` instruction Docker image build hote waqt commands execute karti hai.

Syntax:

```dockerfile
RUN <command>
```

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y nginx
```

Yahan:

1. Ubuntu base image use hogi.
2. Package repository information update hogi.
3. Nginx install hoga.

### RUN ka execution kab hota hai?

`RUN` image build time par execute hota hai, container start hone par nahi.

Example:

```bash
docker build -t app .
```

Build ke waqt `RUN` instructions execute hongi.

### Installed package verify karna

```bash
docker run --rm app nginx -v
```

Explanation:

- `docker run`: New container create aur start karta hai.
- `--rm`: Container exit hone ke baad automatically remove ho jayega.
- `app`: Image name.
- `nginx -v`: Nginx version print karega.

Operating system verify karne ke liye:

```bash
docker run --rm app cat /etc/os-release
```

### RUN instructions aur image size

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update
RUN apt-get install -y nginx
```

Build karne ke baad:

```bash
docker build -t app .
docker images
```

Image size base image ke comparison mein badh sakta hai, kyunki additional packages aur unka data image mein add hota hai.

**Important Technical Clarification:**

Har Dockerfile line ek filesystem layer create nahi karti.

- `RUN`, `COPY`, `ADD`: Generally filesystem layers create karte hain.
- `ENV`, `LABEL`, `EXPOSE`, `USER`: Primarily image configuration/metadata update karte hain.
- `WORKDIR`: Directory create kar sakta hai aur filesystem change kar sakta hai.

Isliye Dockerfile ki lines count karke image size calculate nahi kar sakte.

### Production best practice

Ubuntu/Debian packages install karte waqt:

```dockerfile
RUN apt-get update \
    && apt-get install -y nginx \
    && rm -rf /var/lib/apt/lists/*
```

Is approach se package installation aur temporary package lists cleanup ek hi filesystem layer mein hota hai.

---

## 4. WORKDIR – Set Working Directory

`WORKDIR` Docker image ke andar working directory set karta hai.

Syntax:

```dockerfile
WORKDIR /app
```

Example:

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN pwd
```

Output:

```text
/app
```

Agar hum `WORKDIR` define nahi karte, toh default working directory generally `/` hoti hai.

Root directory mein application files rakhna maintainability ke liye achha approach nahi hai.

### WORKDIR ka effect

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN mkdir logs
```

Resulting directory structure:

```text
/app
└── logs
```

### Multiple WORKDIR instructions

```dockerfile
WORKDIR /app
WORKDIR /app/logs
```

Final working directory:

```text
/app/logs
```

Relative WORKDIR previous working directory ke relative resolve hota hai.

### Verify WORKDIR

```bash
docker run --rm app pwd
```

Expected output:

```text
/app
```

**Remember:** `WORKDIR` subsequent `RUN`, `CMD`, `ENTRYPOINT`, `COPY` aur `ADD` ke relative destination paths ko affect kar sakta hai.

---

## 5. COPY – Copy Files from Build Context

`COPY` local build context se files ya directories ko image filesystem mein copy karta hai.

Syntax:

```dockerfile
COPY <source> <destination>
```

Example project:

```text
docker-demo/
├── Dockerfile
├── index.html
└── admin.html
```

Dockerfile:

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

COPY index.html /app/
```

Build:

```bash
docker build -t app .
```

Verify:

```bash
docker run --rm app ls -l /app
```

Expected output mein `index.html` dikhega.

### COPY destination mein dot aur absolute path

Example 1:

```dockerfile
WORKDIR /app

COPY index.html .
```

Example 2:

```dockerfile
WORKDIR /app

COPY admin.html /app/
```

Dono files `/app` directory mein copy hongi.

Reason:

- `.` current working directory ko represent karta hai.
- `/app/` explicitly absolute destination directory define karta hai.

Result:

```text
/app
├── index.html
└── admin.html
```

### COPY ke important points

1. Source file build context ke andar honi chahiye.
2. `.dockerignore` se excluded files normally build context se remove ho jaati hain.
3. Destination directory missing ho toh Docker required directory create kar sakta hai.
4. COPY image build time par execute hota hai.

**Important:** COPY ka source path host filesystem ka arbitrary path nahi hota. Normal local builds mein source build context ke relative hota hai.

---

## 6. ADD – Copy Files with Additional Capabilities

`ADD` bhi files aur directories ko image mein copy karta hai.

Syntax:

```dockerfile
ADD <source> <destination>
```

Example:

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

ADD docker-tutorial.tar.gz /app/
```

`ADD` ki additional capabilities:

1. Local files copy kar sakta hai.
2. Local tar archives ko automatically extract kar sakta hai.
3. Supported remote URLs se resources fetch kar sakta hai.

### COPY vs ADD

| Feature | COPY | ADD |
|---|---|---|
| Local file copy | Yes | Yes |
| Directory copy | Yes | Yes |
| Local tar archive extraction | No | Yes |
| Remote URL support | No | Yes |
| Git repository support | No | Not as a general Git clone operation |

### COPY kab use karein?

Normal files aur directories copy karne ke liye `COPY` prefer karein.

```dockerfile
COPY index.html /app/
```

### ADD kab use karein?

Jab automatic local archive extraction jaisi functionality genuinely required ho:

```dockerfile
ADD application.tar.gz /app/
```

### Important clarification: Remote URLs

Remote URL ke liye `ADD` available hai, lekin Git repository clone karne ka general replacement nahi hai.

Agar Git repository se source code chahiye, toh explicit Git clone process ya supported Git build context use karna better hai.

**Architect recommendation:** Normal application Dockerfiles mein `COPY` default choice honi chahiye. `ADD` sirf tab use karein jab uski additional functionality ki zarurat ho.

---

## 7. EXPOSE – Document Application Port

`EXPOSE` batata hai ki container ke andar application kaunsa port use karne ke liye intended hai.

Syntax:

```dockerfile
EXPOSE <port>
```

Example:

```dockerfile
FROM nginx:alpine

EXPOSE 80
```

Iska matlab application container ke andar port 80 par listen karne ke liye intended hai.

### EXPOSE aur port mapping mein difference

`EXPOSE` automatically host machine par port publish nahi karta.

Port publish karne ke liye:

```bash
docker run -d -p 8080:80 nginx
```

Meaning:

```text
Host Machine          Container
    8080      ---->      80
```

Browser:

```text
http://localhost:8080
```

| Instruction/Option | Purpose |
|---|---|
| `EXPOSE 80` | Image metadata mein intended port document karta hai |
| `-p 8080:80` | Host port 8080 ko container port 80 se map karta hai |

`EXPOSE` ka dedicated practical alag se karna useful rahega.

---

## 8. USER – Run Commands as a Specific User

Docker images mein default user generally `root` hota hai, agar base image ya Dockerfile kuch aur define na kare.

Root user ke saath application run karna unnecessary security risk create kar sakta hai.

`USER` instruction subsequent build instructions aur container runtime process ke liye user set karti hai.

Syntax:

```dockerfile
USER <username>
```

### Step 1: User create karna

```dockerfile
FROM ubuntu:24.04

RUN useradd -m delta

USER delta
```

Ab subsequent instructions aur default runtime process `delta` user ke context mein execute honge.

### Step 2: Verify current user

```bash
docker build -t app .
```

```bash
docker run --rm app whoami
```

Expected output:

```text
delta
```

### Step 3: Permissions ka issue

Example:

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN useradd -m delta

USER delta

RUN mkdir logs
```

Yeh example directory permissions ke hisaab se fail ho sakta hai, agar `/app` ka ownership `delta` ko write permission nahi deta.

### Correct approach

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN useradd -m delta \
    && chown -R delta:delta /app

USER delta

RUN mkdir logs
```

Ab `delta` user `/app` mein directory create kar sakta hai.

### USER ka correct sequence

```text
1. Required user create karo.
2. Application directories create karo.
3. Required ownership aur permissions set karo.
4. USER instruction se non-root user select karo.
5. Application execute karo.
```

### Production best practice

Application ko unnecessary root privileges ke saath run nahi karna chahiye.

Lekin sirf `USER` set kar dena enough nahi hai. Application files, writable directories aur required permissions bhi correctly configure honi chahiye.

---

## 9. ENV – Define Environment Variables

`ENV` Docker image mein environment variables define karta hai.

Syntax:

```dockerfile
ENV KEY=VALUE
```

Example:

```dockerfile
FROM ubuntu:24.04

ENV ENVIRONMENT=production
```

Verify:

```bash
docker run --rm app printenv ENVIRONMENT
```

Expected output:

```text
production
```

### Multiple environment variables

```dockerfile
ENV APP_NAME=MiniShop
ENV ENVIRONMENT=production
ENV SERVER_PORT=8080
```

### Runtime par environment variable override

Dockerfile:

```dockerfile
ENV ENVIRONMENT=production
```

Runtime:

```bash
docker run --rm -e ENVIRONMENT=development app printenv ENVIRONMENT
```

Output:

```text
development
```

Runtime `-e` option se Dockerfile ke default environment variable ko override kar sakte hain.

### Important security warning

Sensitive information ko Dockerfile mein `ENV` se define nahi karna chahiye.

Avoid:

```dockerfile
ENV DB_PASSWORD=my-secret-password
```

Reason:

Image configuration aur image history/inspection se sensitive information expose ho sakti hai.

Passwords, API keys aur credentials ke liye runtime secrets management use karein.

---

## 10. LABEL – Add Image Metadata

`LABEL` Docker image mein metadata add karta hai.

Syntax:

```dockerfile
LABEL key="value"
```

Example:

```dockerfile
FROM ubuntu:24.04

LABEL maintainer="team@example.com"
LABEL application="MiniShop"
LABEL version="1.0"
```

Build:

```bash
docker build -t app .
```

Labels inspect karna:

```bash
docker image inspect app
```

Sirf labels dekhne ke liye:

```bash
docker image inspect app --format '{{json .Config.Labels}}'
```

Possible output:

```json
{
  "maintainer": "team@example.com",
  "application": "MiniShop",
  "version": "1.0"
}
```

### LABEL ka use

- Application ownership
- Version information
- Build metadata
- Team identification
- Environment-independent image information

**Remember:** LABEL metadata hai. Yeh application ke environment variables ki tarah behave nahi karta.

---

## 11. Complete Dockerfile – All Major Instructions Together

Ab tak seekhi hui instructions ko ek example mein combine karte hain.

Project structure:

```text
docker-demo/
├── Dockerfile
├── index.html
└── admin.html
```

Dockerfile:

```dockerfile
# Base image
FROM ubuntu:24.04

# Image metadata
LABEL application="Docker-Demo"
LABEL version="1.0"

# Install Nginx
RUN apt-get update \
    && apt-get install -y nginx \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy application files
COPY index.html /app/
COPY admin.html /app/

# Define application environment
ENV ENVIRONMENT=production

# Create a non-root user
RUN useradd -m delta \
    && chown -R delta:delta /app

# Run subsequent commands and application as delta
USER delta

# Document intended port
EXPOSE 80
```

Build:

```bash
docker build -t docker-demo .
```

Inspect:

```bash
docker images
```

Image metadata:

```bash
docker image inspect docker-demo
```

Verify environment:

```bash
docker run --rm docker-demo printenv ENVIRONMENT
```

Verify user:

```bash
docker run --rm docker-demo whoami
```

Verify files:

```bash
docker run --rm docker-demo ls -l /app
```

### Important limitation of this combined example

Is example mein Nginx install kiya gaya hai, lekin humne Nginx ko start karne ke liye `CMD` ya `ENTRYPOINT` define nahi kiya.

Isliye yeh complete production-ready web-server Dockerfile nahi hai.

Actual Nginx server run karne ke liye command bhi define karni hogi, aur non-root user ke saath Nginx chalane ke liye uski runtime permissions aur configuration properly handle karni hogi.

---

## 12. Important Dockerfile Instructions – Quick Reference

| Instruction | Purpose | Example |
|---|---|---|
| `FROM` | Base image select | `FROM ubuntu:24.04` |
| `RUN` | Build-time command | `RUN apt-get update` |
| `WORKDIR` | Working directory set | `WORKDIR /app` |
| `COPY` | Local files copy | `COPY . /app` |
| `ADD` | Copy with extra capabilities | `ADD app.tar.gz /app` |
| `EXPOSE` | Intended port document | `EXPOSE 8080` |
| `USER` | Execution user select | `USER appuser` |
| `ENV` | Environment variable set | `ENV ENV=prod` |
| `LABEL` | Image metadata add | `LABEL version="1.0"` |
| `CMD` | Default command/arguments | `CMD ["java","-jar","app.jar"]` |
| `ENTRYPOINT` | Main executable define | `ENTRYPOINT ["java","-jar","app.jar"]` |
| `ARG` | Build-time variable | `ARG APP_VERSION=1.0` |
| `VOLUME` | Mount point declare | `VOLUME /data` |
| `HEALTHCHECK` | Container health command define | `HEALTHCHECK CMD curl -f http://localhost:8080/health` |

Note: Yeh quick reference hai. Har instruction ka detailed behavior aur practical requirements alag ho sakte hain.

---

## 13. Common Mistakes

### Mistake 1: Dockerfile ka incorrect name

Incorrect:

```text
dockerfile
```

Recommended:

```text
Dockerfile
```

### Mistake 2: RUN aur CMD ko same samajhna

```dockerfile
RUN apt-get install -y nginx
```

Build time par execute hota hai.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

Container start hone par default command execute hoti hai.

### Mistake 3: EXPOSE ko port publishing samajhna

```dockerfile
EXPOSE 8080
```

Host port publish nahi karta.

```bash
docker run -p 8080:8080 app
```

Actual port mapping karta hai.

### Mistake 4: COPY ke source ko build context ke bahar rakhna

```dockerfile
COPY /home/user/app.jar /app/
```

Normal local build mein arbitrary host path se copy karna allowed nahi hai.

Source build context ke andar rakhein.

### Mistake 5: Container ko root user ke saath run karna

Production application ke liye non-root user prefer karein, jab tak elevated privileges genuinely required na hon.

### Mistake 6: Secrets ko ENV mein store karna

Credentials ko Docker image mein bake nahi karna chahiye.

---

## 14. Practical Checklist

- [ ] Dockerfile create kiya.
- [ ] `FROM` se base image define ki.
- [ ] `RUN` se packages install kiye.
- [ ] `WORKDIR` se working directory set ki.
- [ ] `COPY` se files copy ki.
- [ ] `ADD` aur `COPY` ka difference samjha.
- [ ] `EXPOSE` ka purpose samjha.
- [ ] `USER` se non-root user set kiya.
- [ ] `ENV` se environment variable define kiya.
- [ ] `LABEL` se image metadata add ki.
- [ ] `docker build` se image build ki.
- [ ] `docker run --rm` se image test ki.
- [ ] `docker image inspect` se image metadata verify ki.

---

## 15. Interview Questions

**Q1. What is the purpose of FROM in Dockerfile?**

FROM defines the base image on top of which the Docker image is built.

**Q2. What is the difference between RUN and CMD?**

RUN executes commands during image build time, whereas CMD defines the default command or arguments executed when a container starts.

**Q3. What is the difference between COPY and ADD?**

COPY copies files and directories from the build context. ADD provides additional capabilities, such as automatic extraction of local tar archives and remote URL downloads.

**Q4. Does EXPOSE publish a container port?**

No. EXPOSE documents the intended container port. Port publishing is performed using Docker runtime options such as `-p`.

**Q5. Why should we use WORKDIR?**

WORKDIR establishes a consistent working directory for subsequent Dockerfile instructions and the default runtime working directory.

**Q6. Why should we use USER?**

USER allows us to run subsequent instructions and the container's default process under a specified user instead of unnecessarily running as root.

**Q7. What is the difference between ENV and LABEL?**

ENV defines environment variables available to processes in the container. LABEL adds metadata to the Docker image.

**Q8. Does every Dockerfile instruction create a filesystem layer?**

No. Instructions such as RUN, COPY and ADD generally create filesystem layers. Instructions such as ENV, LABEL and EXPOSE primarily modify image configuration or metadata.

---

## 16. Final Mental Model

```text
Dockerfile
    |
    v
FROM
    |
    v
RUN
    |
    v
WORKDIR
    |
    v
COPY / ADD
    |
    v
ENV / LABEL
    |
    v
USER
    |
    v
EXPOSE
    |
    v
Docker Image
    |
    v
Docker Container
```

Is lesson ka core takeaway:

- `FROM` batata hai image kis base se banegi.
- `RUN` image build karte waqt commands execute karta hai.
- `WORKDIR` working directory set karta hai.
- `COPY` aur `ADD` files image mein laate hain.
- `USER` execution identity set karta hai.
- `ENV` environment variables define karta hai.
- `LABEL` metadata add karta hai.
- `EXPOSE` intended container port document karta hai.

**Next learning checkpoint:** Dockerfile ki remaining important instructions aur unka practical behavior — especially `ARG`, `VOLUME`, `HEALTHCHECK`, `SHELL` aur `STOPSIGNAL` — samajhna.
