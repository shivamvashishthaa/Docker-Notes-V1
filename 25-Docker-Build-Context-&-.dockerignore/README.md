# Docker Build Context & .dockerignore

## 1. Introduction

Jab hum Docker image build karte hain, toh Docker ko kuch files aur directories ki requirement hoti hai.

In files ko Docker build process ke liye provide kiya jaata hai. Is concept ko **Build Context** kehte hain.

Lekin har project mein bahut saari files hoti hain:

- Source code
- Dependencies
- Logs
- Temporary files
- Git repository
- Environment files
- Build artifacts

In sabhi files ko Docker build ke liye bhejna necessary nahi hota.

Yahin par `.dockerignore` ka role aata hai.

### What is .dockerignore?

`.dockerignore` ek configuration file hai jo Docker ko batati hai ki build context se kaunsi files aur directories exclude karni hain.

Ye conceptually `.gitignore` jaisi hai, lekin iska purpose Docker build context ko control karna hai.

**Benefits:**

1. Smaller build context.
2. Faster build process.
3. Unnecessary files exclude karna.
4. Better cache efficiency.
5. Sensitive files accidentally build context mein jaane se bachana.

## 2. What Is Docker Build Context?

Build context woh set of files aur directories hain jo Docker build ke liye available karayi jaati hain.

Example:

```bash
docker build -t my-app .
```

Yahan final `.` ka meaning hai:

**Current directory ko build context ke roop mein use karo.**

Docker CLI build context ko Docker daemon/build backend tak provide karta hai, jahan Dockerfile ke `COPY` aur `ADD` instructions required files access kar sakte hain.

### Example Project Structure

```text
my-node-app/
|
|-- Dockerfile
|-- package.json
|-- package-lock.json
|-- index.js
|-- message.txt
|-- README.md
|-- node_modules/
|-- .git/
|-- .env
```

Agar hum project directory ke andar ye command execute karte hain:

```bash
docker build -t my-node-app .
```

Toh current directory build context ban jaati hai.

Docker ko `.dockerignore` ke rules ke according eligible files provide ki jaati hain.

### Build Context Flow

```text
          Local Project
                |
                v
         Docker CLI
                |
                v
        Build Context
                |
                v
      Docker Build Backend
                |
                v
       Dockerfile Instructions
                |
                v
           Docker Image
```

Important:

Build context ka matlab ye nahi hai ki har file automatically final image ke andar copy ho jaayegi.

Files build ke liye available hoti hain. Image mein kya copy hoga, ye Dockerfile ki instructions decide karti hain.

## 3. What Is .dockerignore?

`.dockerignore` file Docker build context se unnecessary files exclude karti hai.

Ye file normally project ke build-context root mein create hoti hai.

Example:

```text
my-node-app/
|
|-- Dockerfile
|-- .dockerignore
|-- package.json
|-- package-lock.json
|-- index.js
|-- node_modules/
|-- .env
|-- .git/
```

### .dockerignore Example

```text
node_modules
.git
.env
*.log
coverage
dist
```

Explanation:

| Pattern | Purpose |
|---|---|
| `node_modules` | Node.js dependencies exclude |
| `.git` | Git metadata exclude |
| `.env` | Environment secrets/config exclude |
| `*.log` | Log files exclude |
| `coverage` | Test coverage files exclude |
| `dist` | Generated build directory exclude |

Ab Docker build context mein ye matching files/directories include nahi hongi.

**Important:** `.dockerignore` final image se files delete karne ka mechanism nahi hai. Ye files ko build context se hi exclude karti hai.

## 4. Practical – Create a Node.js Application

Ab ek basic Node.js application create karte hain.

### Step 1: Project directory create karo

```bash
mkdir my-node-app
cd my-node-app
```

Explanation:

- `mkdir` – Directory create karta hai.
- `cd` – Directory ke andar move karta hai.

### Step 2: Node.js project initialize karo

```bash
npm init -y
```

Ye basic `package.json` generate karta hai.

### Step 3: Dependencies install karo

Is practical mein file handling ke liye Node.js ke built-in modules use karenge.

**Technical clarification:** `fs` aur `path` Node.js ke built-in modules hain. Inhe normally `npm install fs` ya `npm install path` karne ki zaroorat nahi hoti.

Humara application kisi external dependency par dependent nahi hai.

### Step 4: package.json configure karo

```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node index.js"
  }
}
```

`"type": "module"` Node.js ko batata hai ki `.js` files mein ES Module syntax use ki ja rahi hai.

Iske bina `import` statements use karte waqt module configuration error aa sakta hai.

### Step 5: index.js create karo

```javascript
import fs from "node:fs";
import path from "node:path";

const messagePath = path.join(process.cwd(), "message.txt");

const message = fs.readFileSync(messagePath, "utf8");

const server = (await import("node:http")).createServer(
    (req, res) => {
        res.writeHead(200, {
            "Content-Type": "text/plain"
        });

        res.end(message);
    }
);

server.listen(3000, "0.0.0.0", () => {
    console.log("Application running on port 3000");
});
```

Explanation:

- `node:fs` – File system operations.
- `node:path` – File paths handle karta hai.
- `readFileSync()` – Message file read karta hai.
- `node:http` – HTTP server create karta hai.
- `0.0.0.0` – Container ke network interfaces par application listen karegi.
- Port `3000` – Application ka port.

### Step 6: message.txt create karo

```text
Hello! This is a Node.js application.
```

### Step 7: Application locally test karo

```bash
node index.js
```

Browser mein open karo:

```text
http://localhost:3000
```

Expected response:

```text
Hello! This is a Node.js application.
```

Application successfully run ho rahi hai.

## 5. Dockerize the Node.js Application

Ab application ke liye Dockerfile create karte hain.

### Dockerfile

```dockerfile
FROM node:18

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 3000

CMD ["node", "index.js"]
```

### Instruction Explanation

**FROM**

```dockerfile
FROM node:18
```

Node.js 18 base image use karta hai.

**WORKDIR**

```dockerfile
WORKDIR /app
```

Container ke andar working directory `/app` set karta hai.

Agar directory exist nahi karti, toh Docker ise create kar sakta hai.

**COPY**

```dockerfile
COPY . .
```

Build context ki eligible files ko container ke `/app` directory mein copy karta hai.

**RUN**

```dockerfile
RUN npm install
```

Dependencies install karta hai.

Is example mein external dependencies nahi hain, lekin real Node.js application mein ye dependencies install karega.

**EXPOSE**

```dockerfile
EXPOSE 3000
```

Image metadata mein document karta hai ki application port 3000 use karti hai.

Ye host port publish nahi karta.

**CMD**

```dockerfile
CMD ["node", "index.js"]
```

Container start hone par application execute karta hai.

## 6. Build the Docker Image

```bash
docker build -t my-node-app .
```

Yahan:

- `docker build` – Image build karta hai.
- `-t my-node-app` – Image ka naam.
- `.` – Current directory build context.

Build output mein kuch aisa dikh sakta hai:

```text
[internal] load build definition
[internal] load .dockerignore
[internal] load build context
[1/5] FROM node:18
[2/5] WORKDIR /app
[3/5] COPY . .
[4/5] RUN npm install
[5/5] CMD ["node", "index.js"]
```

Build context size bhi output mein show ho sakta hai.

Example:

```text
transferring context: 63.75kB
```

Ye Docker build ko provide kiye gaye context ka transfer size hai.

## 7. Problem – Unnecessary Files in Build Context

Suppose project mein `node_modules` directory bhi present hai.

```text
my-node-app/
|
|-- Dockerfile
|-- package.json
|-- package-lock.json
|-- index.js
|-- message.txt
|-- node_modules/
|-- .git/
|-- .env
```

Problem kya hai?

Dockerfile mein hum already ye execute kar rahe hain:

```dockerfile
RUN npm install
```

Matlab dependencies container ke andar install ho rahi hain.

Toh host machine ki `node_modules` directory copy karne ka koi benefit nahi.

Iske alawa:

- `.git` unnecessary hai.
- Logs unnecessary hain.
- `.env` mein secrets ho sakte hain.
- Large generated directories build context ko unnecessarily bada kar sakti hain.

Yahan `.dockerignore` use karna chahiye.

## 8. Create .dockerignore

Project root mein file create karo:

```bash
touch .dockerignore
```

Content:

```text
node_modules
.git
.env
*.log
coverage
dist
```

Ab Docker build ke time matching files exclude ho jayengi.

### Important: .dockerignore vs .gitignore

| Feature | .gitignore | .dockerignore |
|---|---|---|
| Used by | Git | Docker build |
| Purpose | Git tracking se files exclude | Build context se files exclude |
| Example | `node_modules` | `node_modules` |
| Security relevance | Git repository mein accidental commits rokna | Build context mein unnecessary/sensitive files bhejne se bachna |

Dono ka behavior aur scope alag hai.

Agar `.env` `.gitignore` mein hai, iska matlab ye nahi ki Docker build context se bhi automatically exclude ho jayegi.

Uske liye `.dockerignore` mein bhi rule add karna zaroori hai.

## 9. Rebuild After Adding .dockerignore

Ab image dobara build karo:

```bash
docker build -t my-node-app:v2 .
```

Observe karo:

- Build context size reduce ho sakta hai.
- Unnecessary files transfer nahi hongi.
- `COPY . .` mein ignored files available nahi hongi.
- Cache efficiency improve ho sakti hai.
- Sensitive files accidentally copy hone ka risk reduce hoga.

### Before and After

```text
Before .dockerignore:

Project Directory
       |
       v
Large Build Context
       |
       v
Unnecessary Files Included


After .dockerignore:

Project Directory
       |
       v
.dockerignore Rules
       |
       v
Filtered Build Context
       |
       v
Docker Build
```

## 10. Run the Container

```bash
docker run -d \
  --name my-node-container \
  -p 3000:3000 \
  my-node-app:v2
```

Explanation:

- `-d` – Detached mode mein run karta hai.
- `--name` – Container ka name.
- `-p 3000:3000` – Host port 3000 ko container port 3000 se map karta hai.

Browser:

```text
http://localhost:3000
```

Container logs:

```bash
docker logs my-node-container
```

Expected:

```text
Application running on port 3000
```

## 11. Build Context ke Other Sources

Local directory ke alawa Docker build context ke other sources bhi ho sakte hain.

### 1. Local Directory

```bash
docker build -t my-app .
```

Current directory build context hai.

### 2. Git Repository

```bash
docker build -t my-app https://github.com/user/repository.git
```

Git repository ko build context ke roop mein use kiya ja sakta hai.

Real projects mein branch, tag ya commit specify karke reproducible builds improve kiye ja sakte hain.

### 3. Remote Tar Archive

```bash
docker build -t my-app https://example.com/context.tar.gz
```

Remote tar archive ko build context ke roop mein use kiya ja sakta hai.

Ye examples context source ko demonstrate karte hain; remote repository/archive actual build ke liye accessible aur valid hona chahiye.

## 12. Important Technical Clarifications

### 12.1 .dockerignore image size directly reduce nahi karti

`.dockerignore` build context se files exclude karti hai.

Final image size tab reduce hota hai jab excluded files otherwise Dockerfile ke through image mein copy hone wali hoti.

Example:

```dockerfile
COPY . .
```

Agar `node_modules` ignore hai, toh ye directory image mein copy nahi hogi.

Lekin agar Dockerfile mein koi aur instruction us directory ko independently download ya generate karti hai, toh `.dockerignore` us operation ko prevent nahi karti.

### 12.2 .dockerignore security boundary nahi hai

Sensitive files ko ignore karna achhi practice hai, lekin secrets management ka complete solution nahi.

Build-time secrets ke liye BuildKit secret mounts jaise mechanisms use karne chahiye.

Runtime secrets ko environment configuration ya appropriate secret-management mechanism se provide karo.

### 12.3 COPY source build context ke andar hona chahiye

Example:

```dockerfile
COPY . .
```

Build context se eligible files copy karta hai.

Dockerfile normally build context ke bahar ke arbitrary host files ko `COPY` se access nahi kar sakta.

### 12.4 WORKDIR define karna kyun useful hai?

```dockerfile
WORKDIR /app
```

Application ke liye predictable directory set karta hai.

Isse commands aur file paths maintain karna easy hota hai.

### 12.5 .dockerignore cache optimization mein kaise help karti hai?

Suppose `.git` directory mein commit change hua.

Agar `.git` build context se exclude nahi hai, toh context transfer aur broad COPY instructions unnecessarily affected ho sakte hain.

`.dockerignore` se unnecessary files remove karke build context ko stable aur smaller banaya ja sakta hai.

## 13. Interview Questions and Answers

**Q1. What is Docker build context?**

Docker build context is the set of files and directories made available to the Docker build process for instructions such as COPY and ADD.

**Q2. What is the purpose of .dockerignore?**

It excludes unnecessary files and directories from the Docker build context, helping improve build performance and reduce accidental inclusion of sensitive files.

**Q3. What is the difference between .gitignore and .dockerignore?**

`.gitignore` controls which files Git ignores, whereas `.dockerignore` controls which files are excluded from the Docker build context.

**Q4. Does .dockerignore directly reduce Docker image size?**

Not necessarily. It reduces build context size. It can reduce final image size when excluded files would otherwise have been copied into the image.

**Q5. Why should node_modules be excluded from Docker build context?**

When dependencies are installed inside the container using npm ci or npm install, copying the host's node_modules is generally unnecessary and can introduce platform compatibility issues.

**Q6. Does EXPOSE publish a container port?**

No. EXPOSE documents the intended container port. Port publishing requires `-p` or `--publish` with `docker run`.

**Q7. Can Docker COPY access files outside the build context?**

Normally no. COPY sources must be available within the build context, subject to Docker's supported source rules.

**Q8. Why should .env be added to .dockerignore?**

Because environment files may contain sensitive credentials and should not accidentally enter the build context or be copied into the image.

## 14. Practical Checklist

- [ ] Node.js project initialize kiya.
- [ ] package.json create kiya.
- [ ] ES Module configuration samjhi.
- [ ] index.js application create ki.
- [ ] message.txt create ki.
- [ ] Local application test ki.
- [ ] Dockerfile create ki.
- [ ] Docker image build ki.
- [ ] Build context ka meaning samjha.
- [ ] `.dockerignore` create ki.
- [ ] node_modules exclude kiya.
- [ ] .git aur .env exclude kiye.
- [ ] Before/after build context compare kiya.
- [ ] Container run karke application test ki.

## 15. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| Build Context | Files available during Docker build |
| `.dockerignore` | Build context se files exclude karti hai |
| `COPY` | Context se files image filesystem mein copy karta hai |
| `WORKDIR` | Working directory set karta hai |
| `EXPOSE` | Container port document karta hai |
| `-p` | Host aur container port map karta hai |
| `.gitignore` | Git tracking se files exclude karta hai |
| `node_modules` | Node.js dependencies directory |
| `package-lock.json` | Dependency versions lock karta hai |

## 16. Final Mental Model

```text
             Project Files
                  |
                  v
            Build Context
                  |
                  v
            .dockerignore
                  |
                  v
           Filtered Context
                  |
                  v
             Dockerfile
                  |
                  v
             Docker Build
                  |
                  v
              Image
                  |
                  v
             Container
```

**Golden Rule:**

Docker ko sirf wahi files provide karo jo image build karne ke liye required hain.

Smaller and cleaner build context = More efficient and safer Docker builds.

---

## 17. Mentor Checkpoint

Suppose tumhare Node.js project mein ye structure hai:

```text
my-app/
|
|-- Dockerfile
|-- .dockerignore
|-- package.json
|-- package-lock.json
|-- app.js
|-- node_modules/
|-- .git/
|-- .env
|-- logs/
```

Aur Dockerfile mein:

```dockerfile
FROM node:18

WORKDIR /app

COPY . .

RUN npm ci

CMD ["node", "app.js"]
```

**Question 1:** `.dockerignore` mein kaun-kaun si files/directories exclude karoge aur kyun?

**Question 2:** Agar `.env` `.gitignore` mein already present hai, toh kya Docker build context se bhi automatically exclude ho jayegi?

**Question 3:** Agar `.dockerignore` mein `node_modules` add kar diya, toh kya `npm ci` container ke andar execute hone mein koi problem hogi?

Apne answers do. Uske baad hum next Dockerfile topic par move karenge.
