# Docker Image Layers & Build Cache
## 1. Introduction

Jab hum pehli baar Docker image build karte hain, toh build mein comparatively zyada time lag sakta hai.

Lekin jab same Dockerfile se dobara image build karte hain, toh build bahut fast ho sakta hai.

Iske peeche do important concepts hain:

1. Docker Image Layers
2. Docker Build Cache

In concepts ko samajhna important hai because ye help karte hain:

- Docker image build time reduce karne mein.
- Unnecessary commands execute hone se bachane mein.
- Build process optimize karne mein.
- CI/CD pipeline ko faster banane mein.
- Reusable aur efficient Docker images create karne mein.

## 2. What Are Docker Image Layers?

Docker image ek single indivisible file nahi hoti. Ye multiple layers se milkar banti hai.

Dockerfile ki kuch instructions filesystem changes create karti hain. Docker un changes ko image layers ke form mein store karta hai.

### Burger Example

Imagine karo tum ek burger bana rahe ho:

1. Bottom bun.
2. Cheese.
3. Vegetables.
4. Noodles.
5. Top bun.

Har component ek layer ki tarah hai.

Jab sab layers stack hoti hain, tab final burger ready hota hai.

Docker image bhi similar concept follow karti hai:

```text
        Docker Image
     +----------------+
     |   Layer 4      |  COPY
     +----------------+
     |   Layer 3      |  RUN
     +----------------+
     |   Layer 2      |  RUN
     +----------------+
     |   Layer 1      |  Base Image
     +----------------+
```

Final Docker image multiple layers ka combination hoti hai.

### Important Technical Clarification

Har Dockerfile instruction filesystem layer create nahi karti.

Examples:

| Instruction | Filesystem layer? |
|---|---|
| FROM | Base image layers inherit karta hai |
| RUN | Usually new filesystem layer |
| COPY | Usually new filesystem layer |
| ADD | Usually new filesystem layer |
| CMD | Image configuration |
| ENTRYPOINT | Image configuration |
| ENV | Image configuration |
| WORKDIR | Configuration/filesystem metadata; directory creation can produce filesystem changes |
| EXPOSE | Image configuration |

Isliye ye kehna technically accurate nahi hai ki Dockerfile ki har instruction ek filesystem layer create karti hai.

## 3. What Is Docker Build Cache?

Docker build cache ek mechanism hai jo previous builds ke reusable results ko use karta hai.

Suppose tumne ek Dockerfile banaya aur usse image build ki.

```text
Dockerfile
    |
    v
Instruction 1
    |
    v
Instruction 2
    |
    v
Instruction 3
    |
    v
Instruction 4
    |
    v
Final Image
```

First build mein Docker ko required operations perform karne padte hain.

Second build mein agar instructions aur unke relevant inputs unchanged hain, toh Docker cached results reuse kar sakta hai.

### First Build

```text
Step 1 -> Execute
Step 2 -> Execute
Step 3 -> Execute
Step 4 -> Execute

Final Image Created
```

### Second Build

```text
Step 1 -> CACHED
Step 2 -> CACHED
Step 3 -> CACHED
Step 4 -> CACHED

Final Image Created Quickly
```

### Build Cache kaise decide karta hai?

Docker relevant inputs check karta hai, jaise:

- Dockerfile instruction.
- Previous build step ka result.
- COPY/ADD ke source files aur unke metadata.
- Relevant build arguments aur environment inputs.
- Base image aur build configuration.

Agar cache key match hoti hai, Docker cached result reuse kar sakta hai.

**Important:** Sirf Dockerfile unchanged hone se har situation mein cache hit guarantee nahi hota. External inputs, base image changes, build options aur cache availability bhi matter karte hain.

## 4. Practical 1 – Docker Layers and Cache

Ab ek basic Dockerfile create karte hain.

### Step 1: Dockerfile

```dockerfile
FROM ubuntu

RUN apt-get update

RUN apt-get install -y nginx

COPY . /app
```

Is example mein:

- Ubuntu base image use hogi.
- Package indexes update honge.
- Nginx install hoga.
- Current build context ki files `/app` mein copy hongi.

### Step 2: Image build karo

```bash
docker build -t new-app-1 .
```

Observe karo:

```text
[+] Building ...
 => [1/4] FROM ubuntu
 => [2/4] RUN apt-get update
 => [3/4] RUN apt-get install -y nginx
 => [4/4] COPY . /app
```

First build mein layers create/reuse karne aur packages download/install karne mein time lag sakta hai.

### Step 3: Same Dockerfile se dobara build karo

```bash
docker build -t new-app-2 .
```

Expected behavior:

```text
[1/4] CACHED
[2/4] CACHED
[3/4] CACHED
[4/4] CACHED
```

Ab Docker previous build ka cache reuse kar sakta hai.

**Important:** Image tag `new-app-1` se `new-app-2` change karne se build cache invalidate nahi hota. Tag image ka naam hai; cache key ka main input nahi.

## 5. Cache Invalidation – Agar Instruction Change Ho Jaye?

Suppose hum Dockerfile mein ek additional instruction add kar dete hain:

```dockerfile
FROM ubuntu

RUN apt-get update

RUN apt-get install -y nginx

RUN apt-get install -y tree

COPY . /app
```

Ab Docker ko additional installation step execute karna padega.

Expected behavior:

```text
FROM ubuntu             -> CACHED
RUN apt-get update      -> CACHED
RUN install nginx       -> CACHED
RUN install tree        -> EXECUTE
COPY . /app             -> EXECUTE or CACHE
```

Last COPY step ka cache result uske relevant inputs aur preceding result par depend karega.

### Important Rule: Cache Invalidation

Agar kisi build step ka cache miss hota hai, toh uske baad aane wale dependent steps ko bhi generally rebuild karna padta hai.

Example:

```text
Step 1 -> CACHED
Step 2 -> CACHED
Step 3 -> CACHE MISS
Step 4 -> REBUILD
Step 5 -> REBUILD
```

Isliye Dockerfile instructions ka order bahut important hai.

### CMD Change Karne Par Kya Hota Hai?

Example:

```dockerfile
FROM ubuntu

RUN apt-get update

RUN apt-get install -y nginx

CMD ["echo", "Hello"]
```

Agar sirf CMD change hota hai, toh pehle ke filesystem layers reuse ho sakte hain.

CMD image configuration ka part hai; ye normal filesystem layer create nahi karta.

## 6. Real-World Example – Node.js Application

Ab samajhte hain ki Dockerfile optimization real applications mein kaise help karti hai.

Node.js project mein commonly ye files hoti hain:

```text
node-app/
|
|-- package.json
|-- package-lock.json
|-- app.js
|-- README.md
|-- src/
|-- config/
```

### package.json kya karta hai?

`package.json` mein project dependencies aur scripts define hote hain.

Example:

```json
{
  "name": "node-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.21.0"
  }
}
```

Jab hum execute karte hain:

```bash
npm install
```

Toh npm dependencies install karta hai aur commonly `node_modules` directory create hoti hai.

`package-lock.json` dependency versions ko reproducible rakhne mein help karta hai.

## 7. Bad Dockerfile – Copy Everything First

Suppose hum ye Dockerfile likhte hain:

```dockerfile
FROM node:18

WORKDIR /app

COPY . .

RUN npm install

CMD ["node", "app.js"]
```

### Ismein problem kya hai?

`COPY . .` current build context ki saari eligible files ko container mein copy karta hai.

Uske baad `npm install` execute hota hai.

Imagine karo:

- package.json unchanged hai.
- package-lock.json unchanged hai.
- Sirf README.md mein ek comment change hua hai.

Ab kya hoga?

```text
COPY . .
    |
    v
README.md changed
    |
    v
COPY cache miss
    |
    v
RUN npm install cache miss
    |
    v
Dependencies install again
```

Docker ko unnecessary `npm install` dobara execute karna pad sakta hai.

Ye inefficient build pattern hai.

## 8. Optimized Dockerfile – Copy Dependencies First

Better approach hai:

1. package.json copy karo.
2. package-lock.json copy karo.
3. Dependencies install karo.
4. Remaining source code copy karo.

### Optimized Dockerfile

```dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["node", "app.js"]
```

### Explanation

**Step 1: Base image**

```dockerfile
FROM node:18
```

Node.js runtime environment provide karta hai.

**Step 2: Working directory**

```dockerfile
WORKDIR /app
```

Container ke andar `/app` working directory set karta hai.

**Step 3: Dependency files copy**

```dockerfile
COPY package*.json ./
```

`package.json` aur `package-lock.json` copy karta hai, agar dono present hain.

**Step 4: Dependencies install**

```dockerfile
RUN npm ci
```

Lockfile ke according dependencies install karta hai.

`npm ci` automated/CI builds mein generally preferred hai, kyunki ye lockfile-based clean installation karta hai.

**Step 5: Application source copy**

```dockerfile
COPY . .
```

Remaining application files copy karta hai.

**Step 6: Application start**

```dockerfile
CMD ["node", "app.js"]
```

Container start hone par Node.js application execute karta hai.

## 9. Optimized Dockerfile Cache Behavior

Ab different situations compare karte hain.

### Scenario A: Sirf README.md change hui

```text
COPY package*.json ./  -> CACHED
RUN npm ci             -> CACHED
COPY . .               -> REBUILD
CMD                    -> Configuration
```

Dependencies dobara install nahi hongi.

### Scenario B: app.js change hui

```text
COPY package*.json ./  -> CACHED
RUN npm ci             -> CACHED
COPY . .               -> REBUILD
```

Sirf source-code copy wale step ko rebuild karna padega.

### Scenario C: package.json change hui

```text
COPY package*.json ./  -> REBUILD
RUN npm ci             -> REBUILD
COPY . .               -> REBUILD
```

Ab dependencies bhi dobara install hongi, kyunki dependency input change hua hai.

### Scenario D: package-lock.json change hui

Dependency lockfile change hone par bhi `npm ci` ka cache invalidate hoga.

**Conclusion:** Dependencies aur frequently changing source code ko separate COPY instructions mein rakhne se cache reuse improve hota hai.

## 10. Build Context and .dockerignore

Optimization ka ek aur important part hai `.dockerignore`.

Docker build context woh files/directories hain jo Docker build ke liye available hoti hain.

Agar unnecessary files context mein bheji jaati hain, toh:

- Build context unnecessarily bada hota hai.
- Files transfer karne mein time lag sakta hai.
- COPY cache unnecessary invalidate ho sakta hai.
- Secrets galti se build context mein include ho sakte hain.

Node.js project ke liye example `.dockerignore`:

```text
node_modules
.git
.env
npm-debug.log
coverage
dist
```

Important:

- `.env` ko ignore karna secrets ko image mein copy hone se bachane mein help karta hai.
- Agar application ko runtime par environment configuration chahiye, toh environment variables/secrets ko separately provide karo.
- `node_modules` ko host se copy karne ke bajaye container ke andar install karna generally safer hai, especially jab host aur container OS/architecture different ho sakte hain.

## 11. Build Commands for Practical Testing

### Image build

```bash
docker build -t node-app:v1 .
```

### Image rebuild

```bash
docker build -t node-app:v2 .
```

### Build output mein cache details

```bash
docker build --progress=plain -t node-app:v3 .
```

`--progress=plain` build steps ka detailed text output dikhata hai.

### Cache disable karke build

```bash
docker build --no-cache -t node-app:fresh .
```

`--no-cache` normal build-step cache reuse disable karta hai.

Note: Iska matlab ye nahi ki base images ko automatically fresh pull kiya jayega. Base image update check karne ke liye `--pull` bhi use kar sakte ho.

```bash
docker build --pull --no-cache -t node-app:fresh .
```

### Cache-related image information

```bash
docker image history node-app:v1
```

Image ki layer history inspect karne ke liye.

```bash
docker image inspect node-app:v1
```

Image metadata inspect karne ke liye.

## 12. Important Technical Clarifications

### 12.1 Layer aur Cache same cheez nahi hain

| Docker Layer | Docker Cache |
|---|---|
| Image ke filesystem changes ko represent karti hai | Previous build results reuse karta hai |
| Image structure ka part hai | Build optimization mechanism hai |
| Image distribution mein relevant hai | Build time reduce karta hai |

### 12.2 Cached build ka matlab zero work nahi

Agar build cached hai, toh Docker ko build instructions execute nahi karni pad sakti hain. Lekin build orchestration, cache lookup aur final image metadata handling jaise operations phir bhi hote hain.

### 12.3 RUN commands ko combine karna

Ye:

```dockerfile
RUN apt-get update
RUN apt-get install -y nginx
```

Isse better:

```dockerfile
RUN apt-get update \
    && apt-get install -y nginx \
    && rm -rf /var/lib/apt/lists/*
```

Reason:

- `apt-get update` aur install same build step mein hote hain.
- Stale package-index cache ka risk reduce hota hai.
- Temporary package lists cleanup hoti hain.
- Unnecessary image layers reduce ho sakti hain.

### 12.4 Dependency files ka order

Node.js ke liye:

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

Java Maven application mein similar concept:

```dockerfile
COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn package
```

Ye illustrative pattern hai. Actual Maven build mein Maven Wrapper, plugins, parent POM, multi-module structure aur tests ke according dependency caching adjust karni pad sakti hai.

## 13. Interview Questions and Answers

**Q1. What are Docker image layers?**

Docker image layers are filesystem changes or configuration components that are combined to form a Docker image. They enable reuse and efficient image distribution.

**Q2. What is Docker build cache?**

Docker build cache stores reusable results of previous build steps. Docker can reuse these results when the relevant build inputs have not changed.

**Q3. Why is the second Docker build usually faster?**

Because Docker can reuse cached results instead of executing every build instruction again.

**Q4. What happens when a Dockerfile instruction changes?**

If the change invalidates the cache for a step, Docker rebuilds that step and generally the dependent subsequent steps.

**Q5. Why should package.json be copied before application source code?**

Because dependency files change less frequently than application source files. Separating these steps allows Docker to reuse the dependency installation cache when only source code changes.

**Q6. What is the purpose of .dockerignore?**

It excludes unnecessary files from the Docker build context, reducing context size and avoiding unwanted files in the build.

**Q7. What is the difference between --no-cache and --pull?**

`--no-cache` disables normal build-step cache reuse. `--pull` checks for newer versions of the referenced base images.

**Q8. What is the difference between Docker layers and Docker cache?**

Layers are part of image structure, whereas cache is a mechanism used to reuse previous build results.

## 14. Practical Checklist

- [ ] Docker image layers ka concept understand kiya.
- [ ] Filesystem layers aur configuration instructions ka difference samjha.
- [ ] First build aur second build compare kiya.
- [ ] CACHED output identify kiya.
- [ ] Dockerfile instruction change karke cache invalidation observe ki.
- [ ] Node.js bad Dockerfile analyze kiya.
- [ ] Optimized Dockerfile banaya.
- [ ] package.json aur package-lock.json ko pehle copy karne ka reason samjha.
- [ ] npm ci ka role samjha.
- [ ] .dockerignore ka purpose samjha.
- [ ] --no-cache aur --pull ka difference samjha.

## 15. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Docker Layer | Image ka filesystem/configuration component |
| Build Cache | Previous build results ka reuse |
| Cache Hit | Existing cached result reuse hua |
| Cache Miss | Step ko dobara execute karna pada |
| Cache Invalidation | Existing cache result usable nahi raha |
| Build Context | Files available to Docker during build |
| .dockerignore | Build context se files exclude karta hai |
| npm ci | Lockfile-based dependency installation |
| --no-cache | Build-step cache reuse disable karta hai |
| --pull | Base image ko fresh check/pull karne ke liye |

## 16. Final Mental Model

```text
Dockerfile
    |
    v
Instructions
    |
    v
Build Layers / Results
    |
    v
Docker Build Cache
    |
    +---- Cache Hit ----> Reuse Previous Result
    |
    +---- Cache Miss ---> Execute Instruction
    |
    v
Final Docker Image
```

**Golden Rule:**

Frequently changing application code ko Dockerfile mein baad mein copy karo, aur comparatively stable dependency files ko pehle copy karke dependencies install karo.

Isse Docker cache ka maximum practical benefit mil sakta hai.

---

## 17. Mentor Checkpoint – Before Moving Ahead

Ek Node.js application ka Dockerfile hai:

```dockerfile
FROM node:18

WORKDIR /app

COPY . .

RUN npm ci

CMD ["node", "app.js"]
```

Ab developer ne sirf `README.md` mein ek line change ki.

**Question 1:** Kya `npm ci` dobara execute ho sakta hai? Reason explain karo.

**Question 2:** Is Dockerfile ko optimize karne ke liye instructions ka correct order kya hona chahiye?

**Question 3:** Agar `package-lock.json` change ho jaaye, toh kya `npm ci` dobara execute hona chahiye? Kyun?

In teen questions ke answers clear hone ke baad hum Dockerfile ke next topic par move karenge.
