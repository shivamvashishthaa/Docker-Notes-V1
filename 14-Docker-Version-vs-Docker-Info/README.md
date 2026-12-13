# Docker Version & Docker Info Commands

## 1. Introduction

Docker mein kuch commands aisi hoti hain jo directly container create, start ya stop nahi karti, balki Docker environment ki internal information provide karti hain.

Do important commands hain:

```bash
docker version
docker info
```

Inka primary use:

- Docker environment inspect karna.
- Docker Client aur Server ke versions verify karna.
- Docker configuration check karna.
- Production server troubleshooting.
- Runtime, storage, networking aur resource-related information collect karna.

**Basic Difference:**

| Command | Purpose |
|---|---|
| `docker version` | Docker Client, Server aur runtime component versions check karna |
| `docker info` | Complete Docker environment aur configuration inspect karna |

---

# 2. Docker Version Command

## 2.1 Command Execution

```bash
docker version
```

Ye command Docker Client aur Docker Server ke detailed version-related information provide karti hai.

Iska output generally do major sections mein divided hota hai:

1. Client
2. Server

Runtime-related component information bhi server output mein milti hai.

## 2.2 Client Section

Client section Docker CLI ke baare mein information deta hai.

### A. Version

```text
Version: 27.4.0
```

Ye installed Docker Client/CLI ka version batata hai.

### B. API Version

```text
API version: 1.47
```

Docker Client, Docker Daemon ke saath Docker API ke through communicate karta hai.

API version batata hai ki client kis API version ka use kar raha hai.

**Important:** Docker CLI aur Docker Daemon ke beech API compatibility zaroori hai. Different versions ke client aur server communicate kar sakte hain, provided API compatibility maintained ho.

### C. Go Version

```text
Go version: go1.22.10
```

Docker primarily Go programming language mein develop kiya gaya hai.

Ye batata hai ki Docker binary kis Go version se build hui thi.

### D. Git Commit

```text
Git commit: <commit-hash>
```

Ye Docker source code ka commit identifier hota hai jiske basis par release build hui thi.

Troubleshooting mein exact build identify karne ke liye useful hai.

### E. OS / Architecture

Example:

```text
OS/Arch: darwin/arm64
```

Ye Docker Client ke operating system aur CPU architecture ko represent karta hai.

- `darwin` = macOS
- `linux` = Linux
- `arm64` = ARM 64-bit architecture
- `amd64` = x86 64-bit architecture

### F. Context

```text
Context: desktop-linux
```

Docker Context determine karta hai ki Docker CLI kis Docker environment ya endpoint se communicate karega.

Examples:

- `default`
- `desktop-linux`
- Custom remote Docker context

Context inspect karne ke liye:

```bash
docker context ls
```

Current context check karne ke liye:

```bash
docker context show
```

**Important:** CLI local machine par ho sakta hai, lekin selected context remote Docker Engine ko point kar sakta hai.

## 2.3 Server Section

Server section Docker Engine / Daemon ke baare mein information provide karta hai.

Example:

```text
Server:
 Engine:
  Version: 27.4.0
  API version: 1.47
  Minimum API version: 1.24
  Go version: go1.22.10
  Git commit: <commit-hash>
  Built: <build-date>
  OS/Arch: linux/arm64
  Experimental: false
```

### A. Engine Version

Docker Engine ka installed version batata hai.

Client aur Server versions same bhi ho sakte hain aur different bhi.

### B. API Version

Server ka API version batata hai.

### C. Minimum API Version

Ye batata hai ki server kis minimum API version tak requests support karta hai.

Client aur server ke API versions mein compatibility honi chahiye.

### D. Go Version, Git Commit & Build Date

Ye details Docker Engine ke build information ko identify karne mein help karti hain.

### E. OS/Arch

Ye Docker Server ke operating system aur CPU architecture ko represent karta hai.

Client aur Server ka OS/architecture different ho sakta hai, especially jab Docker Desktop ya remote Docker context use ho raha ho.

### F. Experimental

```text
Experimental: false
```

Ye indicate karta hai ki Docker Engine ki experimental features enabled hain ya nahi.

- `true` = experimental features enabled.
- `false` = experimental features disabled.

Production environments mein experimental features ko carefully evaluate karna chahiye.

## 2.4 Runtime Components

Docker container execution ke liye multiple components ka use karta hai.

Example:

```text
containerd:
 Version: 1.7.21

runc:
 Version: 1.1.x

docker-init:
 Version: 0.19.0
```

### A. containerd

Containerd ek container runtime management component hai.

Responsibilities:

- Container lifecycle management.
- Container image handling.
- Container execution ko coordinate karna.
- Container runtime ke saath integration.

### B. runc

`runc` ek low-level OCI-compatible container runtime hai.

Ye actual container process ko configure aur start karne ka kaam karta hai.

### C. docker-init

`docker-init` container ke andar PID 1 ke roop mein process management aur signal handling mein help kar sakta hai.

Docker mein ye `--init` option ke through enable kiya ja sakta hai.

Example:

```bash
docker run --init nginx
```

**Important Technical Clarification:**

Docker architecture ko samajhne ke liye:

- Docker Engine / dockerd: Docker API requests aur orchestration handle karta hai.
- containerd: Container lifecycle manage karta hai.
- runc: Low-level container process create/start karta hai.

Ye components ek hi responsibility perform nahi karte.

---

# 3. Docker Info Command

## 3.1 Command Execution

```bash
docker info
```

`docker info` Docker environment ki detailed configuration aur system-related information display karta hai.

Ye `docker version` se kaafi zyada information provide karta hai.

Iska use production troubleshooting aur server inspection mein bahut useful hai.

## 3.2 Client Information

Output mein client-related information mil sakti hai:

- Docker CLI version.
- Current Docker Context.
- Debug mode.
- Installed CLI plugins.
- Plugin versions.
- Plugin locations.

Example:

```text
Client:
 Version: 27.4.0
 Context: desktop-linux
 Debug Mode: false
 Plugins:
  buildx: Docker Buildx
  compose: Docker Compose
```

### Docker CLI Plugins

Plugins Docker CLI ko additional capabilities provide karte hain.

Examples:

- Buildx: Advanced image building.
- Compose: Multi-container application management.

Plugin details environment ke according different ho sakti hain.

## 3.3 Server Information

Ye `docker info` ka important section hai.

### A. Containers

Example:

```text
Containers: 17
 Running: 3
 Paused: 2
 Stopped: 12
```

Iska meaning:

| Field | Meaning |
|---|---|
| Containers | Total containers |
| Running | Currently running containers |
| Paused | Paused containers |
| Stopped | Stopped/exited containers |

**Important:** Paused container aur stopped container alag states hain.

Paused container ka process execution temporarily freeze hota hai. Stopped container ka main process terminate ho chuka hota hai.

### B. Images

```text
Images: 12
```

Ye locally available Docker images ki total count show karta hai.

Images inspect karne ke liye:

```bash
docker images
```

### C. Server Version

Ye Docker Engine ka version batata hai.

Iski detailed information `docker version` mein bhi milti hai.

---

# 4. Storage Driver

Example:

```text
Storage Driver: overlay2
```

Storage Driver Docker images aur container writable layers ko manage karne mein help karta hai.

### Overlay2

`overlay2` Linux systems par historically widely used storage driver raha hai.

Ye layered filesystem approach use karta hai.

Docker image multiple read-only layers se milkar ban sakti hai.

Container create hone par uske liye writable layer add hoti hai.

Conceptual structure:

```text
Container Writable Layer
------------------------
Image Layer 3
------------------------
Image Layer 2
------------------------
Image Layer 1
```

Multiple containers same image ki read-only layers share kar sakte hain, lekin unki writable layers separate hoti hain.

**Important:** Modern Docker environments mein storage backend aur snapshotter implementation version ke according vary kar sakti hai. Har Docker installation mein `overlay2` assume nahi karna chahiye.

---

# 5. Logging Driver

Example:

```text
Logging Driver: json-file
```

Logging Driver decide karta hai ki Docker container logs kaise store aur manage karega.

`json-file` Docker ka commonly used default logging driver raha hai.

Container logs dekhne ke liye:

```bash
docker logs <container-name>
```

Example:

```bash
docker logs nginx-container
```

Live logs follow karne ke liye:

```bash
docker logs -f nginx-container
```

**Production Note:**

Production environments mein log rotation aur disk usage important hai. Agar logs unlimited grow karte rahe, to disk space exhaust ho sakti hai.

Docker logging configuration mein `max-size` aur `max-file` jaise options useful hain.

---

# 6. Cgroup Configuration

Example:

```text
Cgroup Driver: systemd
Cgroup Version: 2
```

Cgroups ka use container processes ke resource usage ko manage aur control karne ke liye hota hai.

Examples:

- CPU limits.
- Memory limits.
- I/O resource control.

### Cgroup Version

Linux systems mein cgroups ke major versions:

- cgroup v1
- cgroup v2

### Cgroup Driver

Docker aur systemd ke beech resource management integration ko control karta hai.

Common drivers:

- `systemd`
- `cgroupfs`

**Important:** Cgroup version aur cgroup driver alag concepts hain.

- Version = Linux cgroups implementation version.
- Driver = Docker cgroups configuration ko manage karne ke liye kaunsa mechanism use kar raha hai.

---

# 7. Plugins: Network & Volume

Docker info output mein available network aur volume plugins ki information mil sakti hai.

Example:

```text
Plugins:
 Volume: local
 Network: bridge host ipvlan macvlan null overlay
```

## 7.1 Volume Driver

Volume Driver container data persistence manage karne mein help karta hai.

Common example:

```text
local
```

Docker volumes ke through container lifecycle se independent data store kiya ja sakta hai.

## 7.2 Network Drivers

Common Docker network drivers:

| Driver | Purpose |
|---|---|
| bridge | Containers ko bridge network ke through connect karna |
| host | Host networking use karna |
| none | Container ko normal network connectivity na dena |
| overlay | Multiple Docker hosts ke beech networking |
| macvlan | Container ko network par separate MAC identity dena |
| ipvlan | IP-based network identity provide karna |

Default Docker bridge network generally tab use hota hai jab normal `docker run` command mein custom network specify nahi kiya jata.

Example:

```bash
docker network ls
```

**Note:** Available drivers aur plugins installed Docker environment par depend karte hain.

---

# 8. System Information

`docker info` host system aur Docker environment ki information bhi display karta hai.

Example:

```text
Operating System: Ubuntu 24.04 LTS
OSType: linux
Architecture: x86_64
CPUs: 8
Total Memory: 7.8GiB
Kernel Version: ...
```

Important fields:

| Field | Meaning |
|---|---|
| Operating System | Docker daemon host ka OS |
| OSType | OS type |
| Architecture | CPU architecture |
| Kernel Version | Linux kernel version |
| CPUs | Docker host ko available CPU count |
| Total Memory | Docker host ko available memory |

**Important Docker Desktop Clarification:**

Docker Desktop macOS aur Windows par Linux containers ke liye lightweight Linux VM use karta hai.

Isliye `docker info` mein Linux kernel aur Linux environment ki details dikh sakti hain, even when your laptop macOS ya Windows par ho.

Docker Desktop mein reported CPU aur memory resources VM ke allocated resources ko represent kar sakte hain, necessarily laptop ke complete hardware resources ko nahi.

---

# 9. Docker Root Directory

Example:

```text
Docker Root Dir: /var/lib/docker
```

Ye Docker daemon ka data directory hota hai.

Docker is location mein apna internal data store karta hai, jaise:

- Images.
- Container-related data.
- Volumes.
- Other Docker-managed metadata.

Actual directory aur internal layout Docker version aur storage configuration ke according vary kar sakta hai.

**Production Warning:**

Docker Root Directory ko manually delete ya modify nahi karna chahiye.

Aisa karne se Docker resources aur application data damage ho sakte hain.

Docker data directory ka disk usage check karne ke liye:

```bash
docker system df
```

Detailed breakdown:

```bash
docker system df -v
```

---

# 10. Registry Configuration

`docker info` registry-related configuration bhi display kar sakta hai.

Example:

```text
Registry Mirrors:
  https://registry-mirror.example.com
```

Registry ka use Docker images ko store aur distribute karne ke liye hota hai.

Common registry:

- Docker Hub.
- Private container registry.
- Cloud provider registries.

### Insecure Registries

Docker configuration mein insecure registries bhi list ho sakti hain.

Insecure registry generally aise registry endpoint ko represent karti hai jahan Docker normal TLS security expectations enforce nahi karta.

**Production Warning:**

Production environments mein insecure registries avoid karni chahiye. Registry communication ke liye HTTPS/TLS prefer karo.

---

# 11. Docker Version vs Docker Info

| Comparison | docker version | docker info |
|---|---|---|
| Client version | Yes | Yes |
| Server version | Yes | Yes |
| API version | Yes | Not its primary focus |
| Runtime versions | Yes | Not its primary focus |
| Container count | No | Yes |
| Image count | No | Yes |
| Storage driver | No | Yes |
| Logging driver | No | Yes |
| Cgroup configuration | No | Yes |
| Network drivers | No | Yes |
| Host CPU/Memory | No | Yes |
| Docker Root Dir | No | Yes |
| Registry configuration | No | Yes |

**Remember:**

- `docker version` = Docker components ki version information.
- `docker info` = Docker environment ki configuration aur operational information.

---

# 12. Practical Troubleshooting Scenarios

## Scenario 1: Docker Client aur Server Communication Issue

Command:

```bash
docker version
```

Agar Client section show ho raha hai lekin Server section access nahi ho raha, to Docker daemon connectivity issue ho sakta hai.

Linux par check karo:

```bash
sudo systemctl status docker
```

Agar service stopped hai:

```bash
sudo systemctl start docker
```

## Scenario 2: Production Server par Containers Check Karna

Command:

```bash
docker info
```

Check karo:

- Total containers.
- Running containers.
- Paused containers.
- Stopped containers.
- Available images.

Phir individual container details ke liye:

```bash
docker ps -a
```

## Scenario 3: Disk Space Investigation

Agar Docker host ka disk space unexpectedly consume ho raha hai:

```bash
docker system df
```

Detailed breakdown:

```bash
docker system df -v
```

Container logs aur volumes bhi investigate karo.

## Scenario 4: Docker Environment Compatibility

Agar Docker API compatibility issue aa raha hai:

```bash
docker version
```

Client aur Server ke API versions aur minimum supported API version compare karo.

## Scenario 5: Container Resource Investigation

```bash
docker info
```

CPU, memory aur cgroup details inspect karo.

Individual running container resource usage ke liye:

```bash
docker stats
```

---

# 13. Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `docker version` | Client/Server versions |
| `docker info` | Complete Docker environment details |
| `docker context ls` | Available Docker contexts |
| `docker context show` | Current context |
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker images` | Local images |
| `docker network ls` | Docker networks |
| `docker volume ls` | Docker volumes |
| `docker system df` | Docker disk usage |
| `docker stats` | Live resource usage |
| `docker logs <name>` | Container logs |
| `systemctl status docker` | Linux Docker service status |

---

# 14. Practical Checklist

Run these commands on your Docker-enabled Linux machine:

- [ ] `docker version`
- [ ] `docker info`
- [ ] `docker context ls`
- [ ] `docker context show`
- [ ] `docker ps -a`
- [ ] `docker images`
- [ ] `docker system df`
- [ ] `docker network ls`
- [ ] `docker volume ls`
- [ ] `docker stats`

In outputs se ye details identify karo:

- [ ] Docker Client version.
- [ ] Docker Server version.
- [ ] Current context.
- [ ] API version.
- [ ] Runtime components.
- [ ] Running containers.
- [ ] Stopped containers.
- [ ] Local images.
- [ ] Storage driver.
- [ ] Logging driver.
- [ ] Cgroup version.
- [ ] Available CPU and memory.
- [ ] Docker Root Directory.

---

# 15. Interview Questions

### Q1. What is the difference between `docker version` and `docker info`?

**Answer:** `docker version` displays version-related details of Docker Client, Server and runtime components, whereas `docker info` provides detailed information about the Docker environment, including containers, images, storage driver, logging driver, networking, resource configuration and host details.

### Q2. What is Docker Context?

**Answer:** Docker Context defines the Docker endpoint that the Docker CLI communicates with. It allows users to work with local or remote Docker environments.

### Q3. What is a Docker Storage Driver?

**Answer:** A Docker Storage Driver manages how image layers and container writable layers are stored and accessed.

### Q4. What is the difference between containerd and runc?

**Answer:** Containerd manages container lifecycle operations, whereas runc is a low-level OCI runtime responsible for creating and starting container processes.

### Q5. What is a Cgroup?

**Answer:** Control Groups (cgroups) are Linux kernel features used to account for and control resource usage such as CPU and memory for processes.

### Q6. What does Docker Root Directory mean?

**Answer:** It is the directory where the Docker daemon stores its managed data, including image and container-related information.

### Q7. How would you investigate Docker disk usage?

**Answer:**

```bash
docker system df
docker system df -v
```

These commands help identify Docker-managed disk usage.

---

# 16. Final Mental Model

```text
Docker Environment Inspection
          |
          |
     +----+----+
     |         |
     v         v
docker       docker
version      info
     |         |
     v         v
Versions    Environment
     |         |
     v         v
Client      Containers
Server      Images
Runtime     Storage
            Logging
            Networking
            Volumes
            Cgroups
            Host Resources
            Registry
```

**One-line takeaway:**

`docker version` tells you which Docker components and versions are running, while `docker info` tells you how the Docker environment is configured.

---

## 17. Mentor Checkpoint

Abhi hum Docker commands ko step-by-step learn kar rahe hain. Isliye next topic par jump karne se pehle ye practical complete karo.

**Task:** Apne Docker-enabled Linux machine par `docker version` aur `docker info` execute karo.

Inmein se mujhe ye details share karna:

1. Client aur Server version.
2. Current Docker Context.
3. Storage Driver.
4. Logging Driver.
5. Cgroup Version.
6. Running aur Stopped containers.
7. Docker Root Directory.

Uske baad hum outputs ko production troubleshooting perspective se analyse karenge.
