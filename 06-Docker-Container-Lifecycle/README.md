# Docker – Topic 06: Container Lifecycle

## 1. What Is Container Lifecycle?

Container lifecycle ka matlab hai container ke creation se lekar uske removal tak ke different stages.

Jaise human life cycle mein:
- Birth hota hai.
- Person active life jeeta hai.
- Rest karta hai.
- Finally life end hoti hai.

Waise hi Docker container bhi different states se guzarta hai.

Container lifecycle samajhna important hai kyunki isse humein pata chalta hai:

1. Container kab create hota hai?
2. Container kab running state mein hota hai?
3. Container pause kaise hota hai?
4. Container stop kyun hota hai?
5. Container permanently remove kaise hota hai?

Agar container unexpectedly stop ho jaaye, toh lifecycle ki understanding debugging mein help karti hai.

---

## 2. Different States of a Container

Container lifecycle ke important states:

1. Created
2. Running
3. Paused
4. Stopped / Exited
5. Removed

Basic lifecycle:

```text
       Docker Image
            |
            v
         CREATED
            |
            v
         RUNNING
            |
       +----+-----+
       |          |
       v          v
     PAUSED     STOPPED
       |          |
       v          |
    RUNNING       |
       |          |
       +----------+
            |
            v
         REMOVED
```

**Note:** Ye conceptual lifecycle hai. Har container ko har state se guzarna zaroori nahi. Paused state optional hai.

---

## 3. Created State

Created state ka matlab hai Docker ne container create kar diya hai, lekin uska main application process abhi start nahi hua.

Is stage mein Docker:
- Container configuration prepare karta hai.
- Container ka writable filesystem layer create karta hai.
- Required metadata aur settings configure karta hai.
- Container ko start hone ke liye ready karta hai.

### Example

```bash
docker create --name my-container nginx
```

Explanation:

- `docker create`: Image se container create karta hai, lekin start nahi karta.
- `--name`: Container ka name set karta hai.
- `nginx`: Source image.

Container ab created state mein hai.

Check karne ke liye:

```bash
docker ps -a
```

Possible output:

```text
CONTAINER ID   IMAGE   STATUS
abc123         nginx   Created
```

**Important:** Created ka matlab running nahi hota. Container ready hai, lekin application execute nahi ho rahi.

---

## 4. Running State

Running state mein container ka main process execute ho raha hota hai.

Is stage mein:
- Application active hoti hai.
- CPU aur memory resources use ho sakte hain.
- Application requests process kar sakti hai.
- Container apna actual work karta hai.

### Container Start Karna

```bash
docker start my-container
```

Ab previously created container start ho jayega.

Check:

```bash
docker ps
```

Possible output:

```text
CONTAINER ID   IMAGE   STATUS
abc123         nginx   Up 10 seconds
```

### Important Concept: Main Process

Container ka lifecycle uske main process se closely connected hota hai.

Agar main process exit ho jaata hai, toh container stopped state mein chala jaata hai.

Example:

```dockerfile
FROM alpine

CMD ["sleep", "30"]
```

Is container ka main process `sleep 30` hai.

Jab 30 seconds complete ho jaate hain, process exit ho jaata hai aur container stop ho jaata hai.

**Remember:** Container sirf isliye running nahi rehta kyunki image available hai. Uska main process running hona chahiye.

---

## 5. Paused State

Paused state mein container exist karta hai, lekin uske processes temporarily frozen hote hain.

Iska matlab:
- Container remove nahi hua.
- Container stopped bhi nahi hua.
- Processes temporarily suspend hain.
- Resume karne par execution continue ho sakta hai.

Linux par Docker process freezing ke liye cgroups freezer mechanism use karta hai.

### Pause Command

```bash
docker pause my-container
```

### Check Status

```bash
docker ps
```

Status approximately:

```text
Up 2 minutes (Paused)
```

### Resume Command

```bash
docker unpause my-container
```

Ab container ke processes dobara execute kar sakte hain.

### Analogy

Netflix par movie dekh rahe ho.

- Play = Running
- Pause = Paused
- Resume = Unpause

**Important technical point:**

Paused container ke application processes execute nahi karte, lekin container memory release nahi hoti. Isliye paused container ko stopped container ke equivalent mat samajhna.

---

## 6. Stopped / Exited State

Stopped state ka matlab container ka main process execution complete ho gaya hai ya terminate ho gaya hai.

Container exist karta hai, lekin application active nahi hoti.

### Container Stop Hone ke Reasons

1. Application successfully finish ho gayi.
2. Application crash ho gayi.
3. Main process ne error ke saath exit kiya.
4. User ne manually container stop kiya.
5. Container ko kisi external signal ya system event ki wajah se terminate kiya gaya.

### Stop Command

```bash
docker stop my-container
```

Docker normally graceful shutdown ke liye container ke main process ko `SIGTERM` bhejta hai.

Agar configured timeout tak process terminate nahi hota, toh Docker `SIGKILL` bhej sakta hai.

Default stop timeout commonly 10 seconds hota hai for Linux containers, lekin command ya configuration se change ho sakta hai.

Example:

```bash
docker stop -t 20 my-container
```

- `-t 20`: Graceful shutdown ke liye 20 seconds wait karega.
- Uske baad process terminate na ho toh forceful termination ho sakti hai.

### Check Stopped Containers

```bash
docker ps -a
```

Possible output:

```text
CONTAINER ID   IMAGE   STATUS
abc123         nginx   Exited (0) 10 seconds ago
```

`Exited (0)` ka matlab process normally exit hua.

Non-zero exit code generally error ya abnormal termination indicate karta hai, lekin exact reason logs aur application behavior se verify karna chahiye.

### Is Stopping a Container an Error?

Nahi.

Container stop hona normal behavior hai.

Example:
- Batch job complete ho gaya.
- One-time script execute ho gayi.
- Developer ne manually stop kiya.
- Application gracefully shutdown hui.

Har container ko continuously running rehna zaroori nahi.

---

## 7. Removed State

Removed state ka matlab container ko Docker se delete kar diya gaya hai.

Container remove hone par:
- Container metadata remove hota hai.
- Container ka writable layer remove hota hai.
- Container ka normal lifecycle record remove hota hai.
- Container ko directly restart nahi kar sakte.

Lekin original Docker image normally available rehti hai.

Usi image se naya container create kiya ja sakta hai.

### Remove Command

```bash
docker rm my-container
```

Agar container running hai, toh normal `docker rm` remove nahi karega.

Pehle stop karo:

```bash
docker stop my-container
docker rm my-container
```

Ya force removal:

```bash
docker rm -f my-container
```

`-f` running container ko terminate karke remove kar sakta hai.

### Important: Container Data vs Image

Suppose container ke writable layer mein kuch data save kiya tha.

Container remove hone par woh writable-layer data delete ho jayega.

Lekin:
- Docker image remain karti hai.
- Named volumes normally remain karte hain.
- External bind-mounted files remain karte hain.

Example:

```bash
docker rm my-container
```

Ye normally named volumes ko delete nahi karta.

Volumes ko bhi remove karne ke liye `-v` option use hota hai:

```bash
docker rm -v my-container
```

**Warning:** Volume remove karne se persistent application data delete ho sakta hai. Is command ko carefully use karna.

---

## 8. Important Docker Commands

| Command | Purpose |
|---|---|
| `docker create` | Container create karta hai |
| `docker run` | Container create aur start karta hai |
| `docker start` | Existing stopped container start karta hai |
| `docker pause` | Running container pause karta hai |
| `docker unpause` | Paused container resume karta hai |
| `docker stop` | Running container gracefully stop karta hai |
| `docker kill` | Container process ko forcefully terminate karta hai |
| `docker restart` | Container restart karta hai |
| `docker rm` | Container remove karta hai |
| `docker ps` | Running containers show karta hai |
| `docker ps -a` | All containers show karta hai |

### Most Important Difference

**docker run vs docker start**

`docker run`:
- Image se naya container create karta hai.
- Container ko start karta hai.

`docker start`:
- Existing stopped container ko dobara start karta hai.
- Naya container create nahi karta.

Example:

```bash
docker run -d --name web-app nginx
```

Ye naya container create karke start karega.

```bash
docker stop web-app
docker start web-app
```

Ye same existing container ko stop aur restart karega.

---

## 9. Practical Lifecycle Demonstration

Ab ek simple Nginx container ke through lifecycle samajhte hain.

### Step 1: Image Download and Container Run

```bash
docker run -d --name lifecycle-demo nginx
```

Is command mein:
- `docker run`: Create + Start.
- `-d`: Background mode.
- `--name`: Container name.
- `nginx`: Image name.

### Step 2: Running Container Check

```bash
docker ps
```

Container running list mein dikhna chahiye.

### Step 3: Container Pause

```bash
docker pause lifecycle-demo
```

### Step 4: Container Resume

```bash
docker unpause lifecycle-demo
```

### Step 5: Container Stop

```bash
docker stop lifecycle-demo
```

### Step 6: All Containers Check

```bash
docker ps -a
```

Ab container `Exited` status mein show hoga.

### Step 7: Container Start Again

```bash
docker start lifecycle-demo
```

Same container dobara start ho jayega.

### Step 8: Container Remove

```bash
docker stop lifecycle-demo
docker rm lifecycle-demo
```

Ab container remove ho chuka hai.

### Step 9: Image Check

```bash
docker images
```

Nginx image ab bhi available honi chahiye.

Usi image se naya container bana sakte hain:

```bash
docker run -d --name lifecycle-demo-2 nginx
```

---

## 10. Important Clarifications

### 10.1 Container Stop Hone Ka Matlab Container Delete Hona Nahi Hai

```text
Running Container
       |
       v
     STOP
       |
       v
Stopped Container
       |
       v
    START
       |
       v
Running Container
```

Container stopped hone ke baad bhi Docker mein exist karta hai.

### 10.2 Image Aur Container Alag Hain

Image ek template hai.

Container image ka execution instance hai.

Container remove karne se image automatically remove nahi hoti.

### 10.3 Container Remove Hone Par Kya Delete Hota Hai?

Normal removal mein:
- Container writable layer delete hoti hai.
- Container metadata remove hota hai.
- Named volumes normally preserve rehte hain.
- Bind-mounted host files preserve rehti hain.
- Image preserve rehti hai.

### 10.4 Container Automatically Restart Ho Sakta Hai?

Haan. Docker restart policies support karta hai.

Example:

```bash
docker run -d \
  --name restart-demo \
  --restart unless-stopped \
  nginx
```

`--restart unless-stopped` Docker ko container automatically restart karne ke liye configure karta hai, subject to Docker daemon behavior and explicit user stop.

Other common policies:
- `no`
- `always`
- `on-failure`
- `unless-stopped`

---

## 11. Interview Questions & Answers

**Q1. What is the Docker container lifecycle?**

The Docker container lifecycle describes the different states a container goes through, from creation to execution, stopping and removal.

**Q2. What is the difference between created and running state?**

In the created state, Docker has prepared the container but its main process has not started. In the running state, the main process is executing.

**Q3. What happens when a container is paused?**

The container's processes are frozen temporarily. The container still exists, and its processes can resume through `docker unpause`.

**Q4. What happens when a container stops?**

Its main process terminates. The container remains available in Docker and can be restarted using `docker start`.

**Q5. What is the difference between docker run and docker start?**

`docker run` creates and starts a new container from an image, whereas `docker start` starts an existing stopped container.

**Q6. Does stopping a container remove it?**

No. Stopping terminates its main process but preserves the container and its writable layer until it is removed.

**Q7. What happens when we remove a container?**

Docker removes the container metadata and writable layer. The image remains, and separately managed volumes normally remain unless explicitly removed.

**Q8. Why does a container stop automatically?**

A container stops when its main process exits, whether successfully or because of an error or termination signal.

**Q9. Can we restart a removed container?**

No. A removed container cannot be restarted. A new container can be created from the original image.

**Q10. What is the difference between docker stop and docker kill?**

`docker stop` attempts graceful termination using SIGTERM and may later use SIGKILL. `docker kill` sends SIGKILL by default, terminating the process forcefully.

---

## 12. Practical Checklist

- [ ] Container lifecycle ke five states samajhna.
- [ ] Created aur Running ka difference samajhna.
- [ ] Paused aur Stopped ka difference samajhna.
- [ ] Container main process ka role samajhna.
- [ ] `docker create` aur `docker run` ka difference samajhna.
- [ ] `docker start` ka use samajhna.
- [ ] `docker stop` ka graceful shutdown behavior samajhna.
- [ ] `docker rm` ka purpose samajhna.
- [ ] Image aur container ka difference revise karna.
- [ ] Container removal ke baad volumes ka behavior samajhna.

---

## 13. Quick Revision Cheat Sheet

```text
docker create
    |
    v
Container Created

docker start
    |
    v
Container Running

docker pause
    |
    v
Container Paused

docker unpause
    |
    v
Container Running

docker stop
    |
    v
Container Exited

docker start
    |
    v
Container Running

docker rm
    |
    v
Container Removed
```

| State | Application Process | Container Exists? |
|---|---|---|
| Created | Not started | Yes |
| Running | Executing | Yes |
| Paused | Frozen | Yes |
| Stopped | Terminated | Yes |
| Removed | No container process | No |

---

## 14. Final Mental Model

```text
             DOCKER IMAGE
                  |
                  v
              CREATE
                  |
                  v
              CREATED
                  |
                  v
               START
                  |
                  v
              RUNNING
              /      \
             v        v
          PAUSE      STOP
             |        |
             v        v
          PAUSED    EXITED
             |
             v
          UNPAUSE
             |
             v
          RUNNING

       EXITED / CREATED
              |
              v
           DOCKER RM
              |
              v
           REMOVED
```

**Final takeaway:**

- `docker run` = Create + Start.
- `docker start` = Existing container start.
- `docker pause` = Temporarily freeze processes.
- `docker stop` = Gracefully terminate container process.
- `docker rm` = Remove container.

Container stop hona normal hai. Container remove hona permanent lifecycle deletion hai. Original image se naya container create kiya ja sakta hai.

**Next Topic:** Docker Installation & Environment Setup / Docker CLI – depending on the established learning sequence.
