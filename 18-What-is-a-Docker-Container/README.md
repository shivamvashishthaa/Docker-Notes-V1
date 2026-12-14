# Docker Containers – What Is a Container and How Does It Work?

## 1. Introduction

Docker ke baare mein hum aksar sunte hain:

- Docker images create karta hai.
- Docker containers run karta hai.
- Docker application ko container ke andar execute karta hai.

Lekin actual question hai:

**Container exactly hota kya hai?**

Kya container ek Virtual Machine hai?

Kya container ek small server hai?

Ya phir ye kuch completely different hai?

Is concept ko samajhne ke liye humein container ki internal working samajhni hogi.

---

## 2. Relationship Between Docker Image and Container

Docker ke do fundamental concepts hain:

1. Docker Image
2. Docker Container

### Docker Image

Image ek blueprint/template hoti hai jiske basis par container create hota hai.

Image mein generally ye cheezein hoti hain:

- Application code
- Required libraries
- Runtime
- Dependencies
- Filesystem layers
- Default configuration
- Startup command

### Docker Container

Container ek image se create hua isolated runtime environment hai jisme application execute hoti hai.

Simple example:

```text
Docker Image
     |
     | Create
     v
Docker Container
     |
     | Execute
     v
Running Application
```

### Real-World Example: Recipe and Meal

Imagine karo tumhare paas ek recipe book hai.

- Recipe book = Docker Image
- Cooked meal = Docker Container

Recipe book instructions provide karti hai, aur uske basis par actual meal prepare hota hai.

Same tarah Docker image application ka blueprint provide karti hai aur container us application ko execute karta hai.

### Important Point

Ek image se multiple containers create kiye ja sakte hain.

```text
             Docker Image
             nginx:latest
                  |
          +-------+-------+
          |       |       |
          v       v       v
      Container Container Container
          1       2       3
```

Teeno containers same image use kar sakte hain, lekin har container ka apna writable container layer aur runtime state hota hai.

---

## 3. What Exactly Is a Docker Container?

**A Docker container is an isolated runtime environment created from a Docker image, where an application and its dependencies execute as processes on the host operating system.**

Container mein application ko execute karne ke liye required components available hote hain:

- Application code
- Libraries
- Runtime
- Dependencies
- Configuration
- Filesystem environment

Example:

Suppose tumhari application Python mein written hai.

Application ko run karne ke liye Python runtime aur required libraries chahiye.

Docker image mein ye dependencies package ki ja sakti hain.

Jab container create aur start hota hai, toh application us isolated environment mein execute hoti hai.

### Shipping Container Analogy

Shipping container ke andar different goods aur equipment pack kiye jaate hain.

Shipping container ka benefit:

- Goods organized rehte hain.
- Transportation easy hoti hai.
- Different locations par same package transfer kiya ja sakta hai.

Docker container bhi similar problem solve karta hai.

Application aur required dependencies ko ek standardized package mein organize karke different environments mein run karna easier banata hai.

```text
Developer Machine
       |
       v
   Docker Image
       |
       v
    Registry
       |
       v
Production Server
       |
       v
Docker Container
       |
       v
Application Running
```

Isse environment consistency improve hoti hai.

Lekin external dependencies jaise database, network configuration, secrets aur environment-specific settings ko separately manage karna pad sakta hai.

---

## 4. What Happens When a Container Starts?

Ab samajhte hain ki jab hum Docker container run karte hain toh internally kya hota hai.

Example:

```bash
docker run -d nginx
```

Yahan:

- `docker run` = Container create aur start karta hai.
- `-d` = Detached mode; terminal ko occupied kiye bina background mein run karta hai.
- `nginx` = Docker image.

### Step 1: Image Check and Pull

Docker pehle check karta hai ki required image locally available hai ya nahi.

```text
docker run -d nginx
        |
        v
Check Local Image
        |
   +----+----+
   |         |
 Found     Not Found
   |         |
   |         v
   |     Pull Image
   |     from Registry
   |         |
   +----+----+
        |
        v
   Image Available
```

Agar image available nahi hai, toh Docker configured registry se image pull karta hai.

Normally default registry Docker Hub hoti hai.

Example:

```bash
docker pull nginx:1.28
```

Agar image tag specify nahi karte, toh Docker default `latest` tag use karta hai.

### Step 2: Container Creation

Image available hone ke baad Docker us image ke basis par container create karta hai.

Container ke liye Docker configure karta hai:

- Container filesystem and writable layer
- Network configuration
- Process isolation
- Resource controls
- Environment variables
- Startup command

Important:

Container ka filesystem image ke read-only layers aur ek separate writable layer se milkar banta hai.

Container ka filesystem aur network isolated hote hain, lekin iska matlab ye nahi ki container ko apna independent physical disk, NIC ya complete operating system milta hai.

### Step 3: Application Process Starts

Container create hone ke baad uska configured main process start hota hai.

Nginx image ke example mein Nginx server process start hota hai.

Other examples:

| Image | Main Application |
|---|---|
| `nginx` | Nginx server |
| `python` | Python script |
| `node` | Node.js application |
| `postgres` | PostgreSQL server |
| `redis` | Redis server |

Jab main process successfully start hota hai, container running state mein aa jaata hai.

### Complete Flow

```text
docker run -d nginx
        |
        v
Check Image Locally
        |
        v
Pull Image if Required
        |
        v
Create Container
        |
        v
Configure Isolation
        |
        v
Start Main Process
        |
        v
Container Running
```

---

## 5. Containers Are Processes, Not Virtual Machines

Ye Docker ka one of the most important concepts hai.

**A container is not a Virtual Machine.**

Container ek isolated process environment hai jo host operating system ke kernel ko share karta hai.

### Virtual Machine vs Container

| Feature | Virtual Machine | Container |
|---|---|---|
| Kernel | Usually separate guest kernel | Host kernel share karta hai |
| Guest OS | Full guest OS | Full guest OS required nahi |
| Isolation | Hypervisor-based | Kernel namespaces and other controls |
| Startup | Generally heavier | Generally faster |
| Resource usage | Generally higher | Generally lower |
| Execution | VM ke andar processes | Host kernel ke through isolated processes |

### Virtual Machine Architecture

```text
+--------------------------+
|        Application       |
+--------------------------+
|       Guest OS           |
+--------------------------+
|       Hypervisor         |
+--------------------------+
|       Host Hardware      |
+--------------------------+
```

### Container Architecture

```text
+--------------------------+
|     Container 1          |
| Application + Libraries  |
+--------------------------+
|     Container 2          |
| Application + Libraries  |
+--------------------------+
|    Container Runtime     |
+--------------------------+
|       Host Kernel        |
+--------------------------+
|       Host Hardware      |
+--------------------------+
```

Containers host kernel share karte hain.

Isliye har container ko separate complete guest operating system boot karne ki zarurat nahi hoti.

Isi wajah se containers generally lightweight aur fast hote hain.

---

## 6. How Does Container Isolation Work?

Agar containers same host kernel share karte hain, toh phir ek container doosre container ke processes aur resources ko directly kyun nahi dekh sakta?

Iska answer hai Linux kernel isolation mechanisms.

Do important mechanisms:

1. Namespaces
2. Control Groups (cgroups)

### 6.1 Namespaces

Namespaces processes ko isolated views provide karte hain.

Example:

- PID namespace: Process IDs ko isolate karta hai.
- NET namespace: Network interfaces, routing aur network-related resources ko isolate karta hai.
- MNT namespace: Mount points aur filesystem views ko isolate karta hai.
- UTS namespace: Hostname/domain name view ko isolate karta hai.
- IPC namespace: Inter-process communication resources ko isolate karta hai.
- USER namespace: User aur group ID mappings ko isolate karta hai.

### 6.2 Control Groups (cgroups)

Control Groups resources ko account aur limit karne mein help karte hain.

Example:

```text
Host Machine
     |
     +-------------------+
     |                   |
     v                   v
Container 1          Container 2
     |                   |
 CPU Limit           CPU Limit
 Memory Limit        Memory Limit
 I/O Controls        I/O Controls
```

cgroups ke through container ke CPU, memory aur I/O resource usage ko manage kiya ja sakta hai.

**Remember:**

- Namespaces = Isolation of views/resources.
- cgroups = Resource accounting and control.

Namespaces aur cgroups alone complete security boundary nahi hain. Docker capabilities, seccomp, AppArmor/SELinux aur other security controls bhi important hain.

---

## 7. Real-World Analogy: Apartment Building

Imagine karo ek apartment building hai.

Building ke andar multiple apartments hain.

Har apartment:

- Apne residents rakhta hai.
- Apni private space rakhta hai.
- Apne environment mein operate karta hai.

Lekin sab apartments:

- Same building structure share karte hain.
- Common electricity infrastructure use karte hain.
- Common water supply infrastructure use karte hain.

Similarly:

- Host OS = Apartment building.
- Containers = Individual apartments.
- Host kernel = Shared building infrastructure.
- Namespaces = Individual isolation.
- cgroups = Resource usage controls.

Containers isolated hote hain, lekin underlying kernel share karte hain.

---

## 8. Docker Container Lifecycle

Container apne lifecycle mein different states se guzarta hai.

Typical lifecycle:

```text
       Created
          |
          v
       Running
          |
     +----+----+
     |         |
     v         v
   Paused    Stopped
     |         |
     v         v
  Unpaused   Removed
     |
     v
   Running
```

### 8.1 Created

Container create ho gaya hai, lekin uska main process abhi start nahi hua.

Command:

```bash
docker create --name nginx-lab nginx
```

### 8.2 Running

Container ka main process execute ho raha hai.

Command:

```bash
docker start nginx-lab
```

Ya directly:

```bash
docker run -d --name nginx-app nginx
```

### 8.3 Paused

Container ke processes temporarily freeze kiye jaate hain.

Command:

```bash
docker pause nginx-app
```

### 8.4 Unpaused

Paused container ke processes resume hote hain.

Command:

```bash
docker unpause nginx-app
```

### 8.5 Stopped / Exited

Container ka main process terminate ho gaya hai.

Command:

```bash
docker stop nginx-app
```

### 8.6 Removed

Container ko delete kar diya gaya.

Command:

```bash
docker rm nginx-app
```

Note: Running container ko normally remove karne ke liye pehle stop karna padta hai, ya `docker rm -f` se forcefully remove kar sakte hain.

---

## 9. What Does a Container Actually Include?

Container mein generally ye components available hote hain:

| Component | Purpose |
|---|---|
| Application Code | Actual application |
| Libraries | Required software libraries |
| Runtime | Java, Python, Node.js etc. |
| Dependencies | Required packages |
| Configuration | Application settings |
| Filesystem | Image layers + writable layer |

### What Does It Not Include?

Container ko generally complete guest operating system ki zarurat nahi hoti.

For example:

Agar tum Java application ka container run kar rahe ho, toh image mein Java runtime, application JAR aur required dependencies ho sakti hain.

Lekin complete Ubuntu operating system kernel ko separately boot karne ki zarurat nahi hoti.

### Important Clarification

Kuch Docker images mein Ubuntu, Debian, Alpine jaise Linux user-space filesystem components ho sakte hain.

Lekin iska matlab ye nahi ki container apna separate Linux kernel run kar raha hai.

Example:

```text
Ubuntu-based Container
       |
       +-- Ubuntu user-space files
       +-- Libraries
       +-- Application
       +-- Runtime
       |
       v
Host Linux Kernel
```

Container ke andar Ubuntu user-space ho sakta hai, lekin Linux kernel host ka share hota hai.

---

## 10. Why Are Containers Lightweight?

Containers lightweight hone ke kuch important reasons:

1. Separate full guest OS boot nahi karna padta.
2. Host kernel share hota hai.
3. Images layered filesystem use karti hain.
4. Multiple containers common read-only image layers share kar sakte hain.
5. Resource limits aur isolation kernel level par manage ki ja sakti hain.

Example:

```text
                 Docker Image
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Container 1 Container 2 Container 3
          |           |           |
          +-----------+-----------+
                      |
                 Host Kernel
```

Same image use karne par common image layers reuse ho sakti hain.

Har container ka apna writable layer hota hai.

---

## 11. Important Commands – Quick Reference

| Command | Purpose |
|---|---|
| `docker images` | Local images list karta hai |
| `docker ps` | Running containers show karta hai |
| `docker ps -a` | All containers show karta hai |
| `docker run -d nginx` | Detached container create/start karta hai |
| `docker create nginx` | Container create karta hai, start nahi |
| `docker start nginx-lab` | Existing stopped container start karta hai |
| `docker stop nginx-lab` | Container gracefully stop karta hai |
| `docker pause nginx-lab` | Container processes pause karta hai |
| `docker unpause nginx-lab` | Paused processes resume karta hai |
| `docker rm nginx-lab` | Container remove karta hai |
| `docker inspect nginx-lab` | Container details show karta hai |

---

## 12. Important Technical Clarifications

### 12.1 Container Is Not Literally One Process

Container ko isolated process environment kehna zyada accurate hai.

Ek container mein main process aur uske child processes ho sakte hain.

Container ka lifecycle primarily uske main process se tied hota hai.

### 12.2 Main Process Exits, Container Stops

Suppose container ke andar Java application run ho rahi hai.

Agar Java application ka main process terminate ho jaata hai, toh container stopped/exited state mein chala jaata hai.

Container automatically running nahi rahega sirf isliye kyunki filesystem abhi bhi available hai.

Restart policy configured hone par Docker usse dobara start kar sakta hai.

### 12.3 Container Filesystem and Persistence

Container ka writable layer container remove hone par delete ho sakta hai.

Persistent data ke liye Docker volumes ya bind mounts use karne chahiye.

Example:

```bash
docker run -d \
  --name postgres-db \
  -v postgres-data:/var/lib/postgresql/data \
  postgres
```

Yahan PostgreSQL data named volume mein store hota hai, taaki container remove/recreate hone ke baad bhi data preserve ho sake.

### 12.4 Container Does Not Always Mean Linux Container

Linux containers host Linux kernel share karte hain.

Windows containers Windows kernel share karte hain.

Docker Desktop par macOS mein Linux containers run karne ke liye lightweight Linux VM use hoti hai, kyunki macOS Linux kernel provide nahi karta.

---

## 13. Interview Questions

**Q1. What is a Docker container?**

A Docker container is an isolated runtime environment created from a Docker image. It runs an application and its dependencies as processes using the host operating system kernel.

**Q2. Is a Docker container a Virtual Machine?**

No. A container shares the host kernel, whereas a traditional VM runs its own guest operating system and kernel.

**Q3. What is the difference between a Docker image and a container?**

An image is an immutable template containing application files and dependencies. A container is an instantiated runtime environment created from that image.

**Q4. Can multiple containers use the same image?**

Yes. Multiple containers can be created from the same image. They can share read-only image layers while maintaining separate writable layers.

**Q5. Why are containers lightweight?**

Because they share the host kernel and do not require a separate full guest operating system.

**Q6. What happens when a container's main process exits?**

The container transitions to an exited/stopped state. A configured restart policy may cause Docker to start it again.

**Q7. What are namespaces and cgroups?**

Namespaces provide isolation of system resources and views, while cgroups account for and control resource usage such as CPU and memory.

**Q8. What is the difference between `docker create` and `docker run`?**

`docker create` creates a container without starting it. `docker run` creates and starts a container.

**Q9. Does an Ubuntu Docker container have its own Linux kernel?**

No. A normal Linux container based on Ubuntu includes Ubuntu user-space components but shares the host Linux kernel.

---

## 14. Practical Learning Checklist

- [ ] Understand Docker Image vs Container.
- [ ] Understand why one image can create multiple containers.
- [ ] Understand what a container actually is.
- [ ] Understand what happens during `docker run`.
- [ ] Understand container vs Virtual Machine.
- [ ] Understand namespaces.
- [ ] Understand cgroups.
- [ ] Understand container lifecycle states.
- [ ] Understand main process and container termination.
- [ ] Understand image layers and writable container layer.
- [ ] Understand why volumes are required for persistent data.

---

## 15. Final Mental Model

```text
                 Docker Image
             (Application Blueprint)
                      |
                      v
                Create Container
                      |
                      v
             Configure Isolation
                      |
                      v
              Start Main Process
                      |
                      v
              Container Running
                      |
             +--------+--------+
             |                 |
             v                 v
         Process Runs      Process Exits
             |                 |
             v                 v
         Application       Container Stops
          Working               |
                                v
                        Restart Policy
```

**One-line revision:**

- Image = Blueprint.
- Container = Isolated runtime environment.
- Main process = Container ka primary execution process.
- Namespaces = Isolation.
- cgroups = Resource management.
- Host kernel = Shared kernel.
- Volume = Persistent data storage.

---

## 16. Next Topic – Container Lifecycle Practical

Next practical session mein hum lifecycle ko actual Docker commands ke saath implement karenge.

Hum verify karenge:

1. `docker create` se container create karna.
2. `docker start` se start karna.
3. `docker ps` aur `docker ps -a` se states check karna.
4. `docker pause` aur `docker unpause` test karna.
5. `docker stop` se container stop karna.
6. `docker rm` se container remove karna.
7. Main process terminate hone par container state observe karna.

**Mentor Checkpoint:**

Suppose tumne ek Ubuntu container start kiya aur uske andar Bash shell open ki.

Tumne shell se `exit` execute kar diya.

**Question:** Container kyun stop ho jaata hai, jabki Ubuntu image aur container filesystem abhi bhi available hain?

Iska answer main process aur container lifecycle ke relationship mein chhupa hai.
