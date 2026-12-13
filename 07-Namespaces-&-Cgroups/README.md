# Container Isolation – Namespaces & cgroups

## 1. The Problem: If Containers Share the Same Kernel, How Are They Isolated?

Hum already samajh chuke hain:

- Containers host operating system ka kernel share karte hain.
- Containers lightweight hote hain.
- Containers virtual machines ki tarah separate guest OS run nahi karte.

Ab naturally kuch questions aate hain:

1. Agar containers same kernel share karte hain, toh ek container doosre container ke processes kyun nahi dekh sakta?
2. Ek container doosre container ki files access kyun nahi kar sakta?
3. Ek container poore server ki CPU aur memory consume kyun nahi kar sakta?
4. Agar ek container mein memory leak ho jaaye, toh kya poora server crash ho sakta hai?

In questions ke answers Linux ke do important features mein milte hain:

- **Namespaces:** Isolation of visibility.
- **cgroups:** Control of resource usage.

Important baat: Ye Docker ke inventions nahi hain. Ye Linux kernel features hain, jinhe Docker containers ke liye configure aur manage karta hai.

---

## 2. What Is Isolation?

Isolation ka matlab hai ki multiple containers ek hi host par run karte hue bhi apne-apne restricted environment mein operate karein.

Example:

```text
                 Linux Host
                      |
              Shared Kernel
                      |
           +----------+----------+
           |                     |
           v                     v
       Container A          Container B
           |                     |
       Process A             Process B
       Filesystem A          Filesystem B
       Network A             Network B
```

Dono containers same underlying host aur kernel share karte hain, lekin unhe isolated views aur resources provide kiye ja sakte hain.

### Real-Life Analogy

Imagine karo ek large office building hai.

- Team A ka apna workspace hai.
- Team B ka apna workspace hai.
- Dono same building mein hain.
- Dono same electricity aur infrastructure use karte hain.
- Lekin Team A ko Team B ke private documents automatically visible nahi hain.

Building common hai, lekin workspaces isolated hain.

Isi tarah containers common kernel share karte hain, lekin namespaces unke views ko isolate karte hain.

---

## 3. Linux Namespaces

<badge color="success">Concept 1 – What can a container see?</badge>

Namespace Linux kernel ka feature hai jo processes ko system resources ke isolated views provide karta hai.

Simple definition:

**Namespace defines what a process can see.**

Container ke context mein namespaces decide karte hain ki container ko kaunse processes, network interfaces, filesystem mounts, users aur other resources visible honge.

### 3.1 Types of Namespaces

Linux mein multiple types ke namespaces hote hain.

| Namespace | Purpose |
|---|---|
| PID | Process IDs aur process visibility isolate karta hai |
| NET | Network interfaces, routes aur network stack isolate karta hai |
| MNT | Mount points aur filesystem views isolate karta hai |
| UTS | Hostname aur domain name isolate karta hai |
| IPC | Inter-process communication resources isolate karta hai |
| USER | User aur group ID mappings isolate karta hai |
| CGROUP | Cgroup hierarchy ka isolated view provide karta hai |
| TIME | System clocks ke virtualized views provide karta hai |

### 3.2 PID Namespace

PID ka full form hai Process ID.

Normal Linux system mein processes ko unique process IDs assign hote hain.

PID namespace ki help se ek container ko apna isolated process view mil sakta hai.

Example:

```text
Host System
|
+-- PID 1   systemd
|
+-- PID 500 nginx
|
+-- PID 700 java
|
+-- Container A
|      |
|      +-- PID 1  java
|      +-- PID 2  worker
|
+-- Container B
       |
       +-- PID 1  nginx
       +-- PID 2  worker
```

Container A aur Container B dono ke andar PID 1 ho sakta hai.

Lekin host par ye processes different host PIDs se associated honge.

**Benefit:** Container ke andar processes ka isolated view maintain hota hai.

Note: Host ke privileged processes container processes ko dekh sakte hain. Namespace isolation ka matlab ye nahi ki host se processes completely invisible ho jaate hain.

### 3.3 NET Namespace

NET namespace networking ko isolate karta hai.

Iske through containers ke apne:
- Network interfaces.
- IP addresses.
- Routing tables.
- Network configuration.
- Network-related resources.

ho sakte hain.

Example:

```text
              Host Machine
                   |
          +--------+--------+
          |                 |
          v                 v
     Container A       Container B
          |                 |
       eth0              eth0
          |                 |
       172.x.x.2        172.x.x.3
```

Dono containers apne isolated network namespaces mein same interface name `eth0` use kar sakte hain.

**Important:** Har container ko hamesha ek unique IP milna guaranteed nahi hai. Ye configured Docker network aur networking mode par depend karta hai. Host networking mode mein container host ka network namespace share kar sakta hai.

### 3.4 MNT Namespace

MNT ka matlab Mount Namespace hai.

Ye container ko filesystem ke mount points ka isolated view provide karta hai.

Example:

```text
Container A
|
+-- /app
+-- /etc
+-- /var

Container B
|
+-- /app
+-- /etc
+-- /var
```

Dono containers mein same paths ho sakte hain, lekin unke mounted filesystems aur filesystem views different ho sakte hain.

Isse containers ke filesystem views separate rakhne mein help milti hai.

### 3.5 UTS Namespace

UTS namespace hostname aur domain name ko isolate karta hai.

Example:

```text
Container A
Hostname: order-service

Container B
Hostname: payment-service
```

Dono containers apne hostname ke saath operate kar sakte hain.

### 3.6 IPC Namespace

IPC ka full form Inter-Process Communication hai.

Ye IPC-related resources ko isolate karta hai, jaise:
- System V IPC.
- POSIX message queues.

Isse different containers ke processes ke beech IPC resources ka separation maintain kiya ja sakta hai.

### 3.7 USER Namespace

USER namespace user aur group IDs ko isolate aur map karne mein help karta hai.

Example:

Container ke andar process root user (UID 0) ke roop mein run ho sakta hai, lekin host par woh unprivileged user ID se mapped ho sakta hai.

Isse privilege isolation improve ho sakti hai.

---

## 4. Why Are Namespaces Important?

Agar namespaces ka use nahi hota, toh processes aur resources ke visibility boundaries maintain karna difficult ho sakta tha.

Namespaces help karte hain:

1. Process visibility isolate karne mein.
2. Network views separate rakhne mein.
3. Filesystem mount views isolate karne mein.
4. Hostname aur IPC resources separate rakhne mein.
5. User identity mapping control karne mein.

**Namespaces ka main question:**

"Who can see what?"

---

## 5. Linux cgroups (Control Groups)

<badge color="success">Concept 2 – How much can a container use?</badge>

cgroups ka full form hai **Control Groups**.

Ye Linux kernel ka feature hai jo processes ke resource consumption ko organize, monitor aur limit karne mein help karta hai.

Simple definition:

**cgroups define how much resources a process or group of processes can use.**

Important resources:

- CPU.
- Memory.
- Disk I/O.

### 5.1 Why Do We Need cgroups?

Suppose ek server par 3 containers run kar rahe hain.

```text
                 Linux Server
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       App A        App B        App C
```

Ab imagine karo App A mein memory leak aa gaya.

Application continuously memory consume kar rahi hai.

Agar resource limits configured nahi hain, toh App A system ki available memory exhaust kar sakti hai.

Possible consequences:
- Other applications slow ho sakti hain.
- System memory pressure increase ho sakta hai.
- Processes terminate ho sakte hain.
- Host par OOM (Out of Memory) conditions aa sakti hain.

cgroups resource consumption ko control karne mein help karte hain.

### 5.2 CPU Limit

Suppose hum kisi container ko maximum 1 CPU worth of processing capacity dena chahte hain.

Docker command:

```bash
docker run -d \
  --name cpu-limited-app \
  --cpus="1" \
  nginx
```

Explanation:

- `-d`: Background mode.
- `--name`: Container ka name.
- `--cpus="1"`: Container ko maximum 1 CPU worth processing capacity deta hai.
- `nginx`: Image name.

Ye limit CPU time ko control karti hai. Iska matlab ye nahi ki container ko ek specific physical CPU core permanently allocate kar diya gaya hai.

### 5.3 Memory Limit

Suppose hum container ko maximum 500 MB memory dena chahte hain.

```bash
docker run -d \
  --name memory-limited-app \
  --memory="500m" \
  nginx
```

Explanation:

- `--memory="500m"`: Container ki memory usage limit set karta hai.
- `500m`: Approximately 500 MiB.

Agar container configured memory limit cross karne ki condition mein pahunchta hai, toh OOM handling ke through container ke processes terminate ho sakte hain.

**Important:** Memory limit ka matlab ye nahi ki application hamesha exactly 500 MB use karegi. Ye maximum permitted limit hai.

### 5.4 Disk I/O Limit

cgroups supported Linux configurations mein disk I/O resources ko bhi control kar sakte hain.

Example concept:

- Ek container bahut heavy disk operations perform kar raha hai.
- Dusre containers ki disk performance impact ho sakti hai.
- I/O controls ke through resource consumption manage kiya ja sakta hai.

Docker mein supported I/O controls ke examples:

```bash
docker run -d \
  --name io-limited-app \
  --device-read-bps /dev/sda:10mb \
  nginx
```

Note: Ye example host par `/dev/sda` device assume karta hai. Actual device aur support environment ke according verify karna hota hai. Har host par same device name available nahi hota.

---

## 6. Namespaces vs cgroups

Ye dono concepts ek doosre ke replacement nahi hain. Dono different problems solve karte hain.

| Feature | Namespaces | cgroups |
|---|---|---|
| Main Purpose | Isolation | Resource Control |
| Main Question | What can you see? | How much can you use? |
| Processes | Process visibility | CPU/memory accounting and control |
| Network | Network namespace | Network-related resource accounting/control where supported |
| Filesystem | Mount view isolation | Filesystem I/O control |
| Memory | No direct memory limit | Memory limit/control |
| CPU | No direct CPU limit | CPU limit/control |

### Simple Example

Imagine karo ek office building mein do teams hain.

**Namespaces:**
- Team A apne documents dekhegi.
- Team B apne documents dekhegi.
- Dono ke workspaces separate hain.

**cgroups:**
- Team A ko 4 computers use karne ki permission.
- Team B ko 2 computers use karne ki permission.
- Dono ke resources controlled hain.

Isliye:

- Namespaces = Visibility isolation.
- cgroups = Resource control.

---

## 7. How Do Namespaces and cgroups Work Together?

Dono features milkar container isolation ka important foundation provide karte hain.

```text
                 Linux Kernel
                      |
          +-----------+-----------+
          |                       |
          v                       v
      Namespaces                cgroups
          |                       |
          v                       v
   Visibility Isolation     Resource Control
          |                       |
          +-----------+-----------+
                      |
                      v
               Container Isolation
```

Example:

```text
                  Linux Host
                      |
          +-----------+-----------+
          |                       |
          v                       v
      Container A             Container B
          |                       |
     PID Namespace           PID Namespace
     NET Namespace           NET Namespace
     MNT Namespace           MNT Namespace
          |                       |
     CPU Limit 1             CPU Limit 1
     RAM Limit 500MB         RAM Limit 300MB
          |                       |
          +-----------+-----------+
                      |
                Shared Kernel
```

Container A aur B:
- Apna isolated process view rakh sakte hain.
- Apne network aur filesystem views rakh sakte hain.
- Configured resource limits ke andar operate kar sakte hain.

Isse ek container ke uncontrolled resource consumption ka impact manage karna easier hota hai.

---

## 8. What Is Docker's Role?

Ek important clarification:

**Docker namespaces aur cgroups invent nahi karta. Ye Linux kernel features hain.**

Docker in features ko configure aur manage karne ke liye container runtime ecosystem ka use karta hai.

Simplified workflow:

```text
              Docker CLI
                  |
                  v
             Docker Engine
                  |
                  v
             Container Runtime
                  |
                  v
              Linux Kernel
                  |
          +-------+-------+
          |               |
          v               v
      Namespaces        cgroups
          |               |
          v               v
      Isolation       Resource Limits
```

Docker engineer ko manually namespaces aur cgroups configure karne ki requirement se bachata hai.

Hum Docker CLI ke through configuration provide kar sakte hain.

Example:

```bash
docker run -d \
  --name order-service \
  --cpus="1" \
  --memory="500m" \
  nginx
```

Is example mein:
- CPU limit configure ki gayi hai.
- Memory limit configure ki gayi hai.
- Docker container ke isolation mechanisms setup karta hai.

Actual implementation Linux kernel, Docker configuration aur selected runtime par depend karti hai.

---

## 9. Real-World Impact

Production systems mein ek host par multiple containers run ho sakte hain.

Example:

```text
                  Production Server
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      User Service   Order Service  Payment Service
          |              |              |
       500 MB          700 MB          500 MB
       1 CPU           1 CPU           0.5 CPU
```

Resource limits aur isolation ki help se:

1. Multiple applications ek host par run kar sakti hain.
2. Resource consumption predictable banaya ja sakta hai.
3. Ek application ki uncontrolled resource usage ka impact limit kiya ja sakta hai.
4. Infrastructure utilization improve ho sakta hai.
5. Container orchestration easier hoti hai.

### Kubernetes Connection

Kubernetes mein bhi resource requests aur limits define karte hain.

Example:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

- `requests`: Scheduling ke liye resource requirement.
- `limits`: Resource usage ki upper boundary.

Kubernetes ultimately container runtime aur host kernel ke resource-control mechanisms ke saath kaam karta hai.

Iska detailed practical implementation hum Kubernetes learning track mein separately cover karenge.

---

## 10. Important Security Clarifications

Container isolation useful hai, lekin iska matlab perfect security nahi hai.

Containers host kernel share karte hain, isliye kernel vulnerabilities aur incorrect configurations security risks create kar sakti hain.

Production mein additional security controls bhi important hain:

1. Run containers as non-root users wherever possible.
2. Avoid unnecessary Linux capabilities.
3. Use read-only filesystems where practical.
4. Apply seccomp profiles.
5. Use AppArmor or SELinux where available.
6. Keep Docker Engine and host kernel updated.
7. Use trusted and scanned images.
8. Avoid exposing unnecessary host resources.

**Remember:** Namespaces + cgroups container isolation ka foundation hain, complete security solution nahi.

---

## 11. Interview Questions & Answers

**Q1. What are Linux namespaces?**

Linux namespaces are kernel features that provide isolated views of system resources to processes, such as process IDs, network interfaces, mount points and user IDs.

**Q2. What are cgroups?**

Control groups are Linux kernel features used to organize, monitor and control resource consumption of processes, including CPU and memory.

**Q3. What is the difference between namespaces and cgroups?**

Namespaces control resource visibility and isolation, whereas cgroups control and limit resource consumption.

**Q4. How can two containers have the same PID 1?**

Each container can have its own PID namespace. Therefore, processes inside different containers can both see themselves as PID 1 while having different process IDs from the host perspective.

**Q5. How do containers limit memory usage?**

On Linux, Docker can configure memory limits through cgroups. If a container exceeds its permitted memory under applicable conditions, OOM handling may terminate processes.

**Q6. Does Docker create namespaces and cgroups?**

No. They are Linux kernel features. Docker and its runtime configure and use these features for container isolation and resource management.

**Q7. Can one container consume all host CPU resources?**

Without appropriate resource controls, a container may consume a large portion of available CPU capacity. CPU limits through cgroups can restrict its CPU usage.

**Q8. Are containers completely secure because of namespaces and cgroups?**

No. They provide isolation and resource controls, but additional security mechanisms and proper configuration are required.

**Q9. What happens if a container has a memory leak?**

If its memory usage reaches the configured cgroup limit, OOM handling may terminate one or more processes. The exact outcome depends on the memory configuration and host conditions.

**Q10. Does every Docker container have a separate kernel?**

No. Standard Linux containers share the host kernel. They use isolation mechanisms such as namespaces and cgroups.

---

## 12. Practical Checklist

- [ ] Isolation ka meaning samajhna.
- [ ] Linux namespaces ka purpose samajhna.
- [ ] PID namespace samajhna.
- [ ] NET namespace samajhna.
- [ ] MNT namespace samajhna.
- [ ] UTS namespace samajhna.
- [ ] IPC namespace samajhna.
- [ ] USER namespace samajhna.
- [ ] cgroups ka purpose samajhna.
- [ ] CPU limits samajhna.
- [ ] Memory limits samajhna.
- [ ] Disk I/O controls ka concept samajhna.
- [ ] Namespaces vs cgroups difference samajhna.
- [ ] Docker ka role samajhna.
- [ ] Container isolation aur complete security ke difference ko samajhna.

---

## 13. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Namespace | What can a process see? |
| PID Namespace | Process visibility |
| NET Namespace | Network isolation |
| MNT Namespace | Mount/filesystem view isolation |
| UTS Namespace | Hostname isolation |
| IPC Namespace | IPC resource isolation |
| USER Namespace | User ID mapping/isolation |
| cgroups | How much can a process use? |
| CPU Limit | CPU usage control |
| Memory Limit | Memory usage control |
| Docker | Uses kernel features through its runtime ecosystem |

### Two Most Important Commands

CPU limit:

```bash
docker run -d --cpus="1" nginx
```

Memory limit:

```bash
docker run -d --memory="500m" nginx
```

---

## 14. Final Mental Model

```text
                 CONTAINERS
                      |
              Shared Linux Kernel
                      |
             +--------+--------+
             |                 |
             v                 v
         NAMESPACES          CGROUPS
             |                 |
             v                 v
       What can you see?  How much can you use?
             |                 |
             v                 v
       Visibility          Resource
       Isolation           Control
             |                 |
             +--------+--------+
                      |
                      v
             Container Isolation
                      |
                      v
        Multiple Containers on One Host
```

**Final takeaway:**

- Namespaces decide what a container can see.
- cgroups decide how much resources it can consume.
- Dono Linux kernel features hain.
- Docker in features ko configure aur manage karna easier banata hai.
- Isolation aur resource control milkar containers ko shared host par efficiently run karne mein help karte hain.
