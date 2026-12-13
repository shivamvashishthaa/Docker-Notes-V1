# Docker Operational Commands – Images & Containers

## 1. Introduction

Docker fundamentals complete karne ke baad ab hum Docker ke operational commands samjhenge.

In commands ka use mainly do resources manage karne ke liye hota hai:

1. Docker Images
2. Docker Containers

Is lesson mein hum seekhenge:

- Docker Hub se images pull karna.
- Local images list karna.
- Images aur containers inspect karna.
- Containers run karna.
- Background aur interactive containers manage karna.
- Containers ke andar enter karna.
- Container processes aur logs check karna.
- Host aur container ke beech files copy karna.
- Containers aur images delete karna.

---

# 2. Docker Images Pull Karna

## 2.1 Docker Pull Command

Agar hume Docker Hub se koi image apne local Docker environment mein download karni hai, to hum `docker pull` command use karte hain.

Syntax:

```bash
docker pull <image-name>:<tag>
```

Examples:

```bash
docker pull ubuntu
docker pull fedora
docker pull mysql
```

Agar tag specify nahi karte, to Docker default `latest` tag use karta hai.

Example:

```bash
docker pull ubuntu
```

Equivalent:

```bash
docker pull ubuntu:latest
```

### Docker Pull Internally Kaise Work Karta Hai?

Jab hum command execute karte hain:

```bash
docker pull ubuntu
```

To Docker registry se image download karta hai.

Important distinction:

- `docker pull` explicitly registry se image pull karta hai.
- Docker local image cache ko use karke unnecessary duplicate layers download karne se bach sakta hai.
- Agar image local mein already available hai, tab bhi `docker pull` registry se updated manifest/layers check kar sakta hai.

### Docker Hub Kya Hai?

Docker Hub ek container image registry hai.

Comparison:

| Platform | Purpose |
|---|---|
| GitHub | Source code host karna |
| Docker Hub | Container images host karna |

Docker Hub par official images aur community images dono available hain.

Examples:

- Ubuntu
- Fedora
- MySQL
- Nginx
- Redis
- PostgreSQL

Official Docker Hub website:

https://hub.docker.com/

Image pull karne se pehle documentation aur available tags check karna useful hota hai.

**Production Tip:** Production mein `latest` par blindly depend mat karo. Explicit version tags use karo, aur critical deployments mein verified image digest pin karne par bhi consider karo.

---

# 3. Local Docker Images List Karna

## 3.1 Docker Images

Command:

```bash
docker images
```

Alternative:

```bash
docker image ls
```

Ye command local Docker environment mein available images ki list show karti hai.

Example output:

```text
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
ubuntu       latest    abc123         2 weeks ago    78MB
fedora       latest    def456         1 week ago     180MB
mysql        latest    ghi789         3 days ago     600MB
```

Important columns:

| Column | Meaning |
|---|---|
| REPOSITORY | Image ka naam |
| TAG | Image version/identifier |
| IMAGE ID | Image ka unique identifier |
| CREATED | Image creation information |
| SIZE | Image size |

### Specific Image Search Karna

```bash
docker images ubuntu
```

Ye Ubuntu-related local images filter karke show karega.

---

# 4. Docker Image Inspect

## 4.1 Command

Agar hume kisi image ke baare mein detailed information chahiye, to:

```bash
docker image inspect ubuntu
```

Alternative:

```bash
docker inspect ubuntu
```

`docker image inspect` specifically image inspect karne ke liye clearer command hai.

Output JSON format mein aata hai.

## 4.2 Image Inspect Se Kya Information Milti Hai?

Important fields:

| Field | Meaning |
|---|---|
| Id | Image ID |
| RepoTags | Image ke repository tags |
| RepoDigests | Registry se associated immutable digest references |
| Created | Image creation timestamp |
| Architecture | CPU architecture |
| Os | Operating system |
| Size | Image size in bytes |
| RootFS | Filesystem layers information |
| Config.Env | Image environment variables |
| Config.Entrypoint | Default entrypoint |
| Config.Cmd | Default command |
| Config.WorkingDir | Default working directory |
| Config.ExposedPorts | Image metadata mein declared ports |
| Config.Volumes | Declared volume paths |

Example:

```bash
docker image inspect ubuntu
```

### A. Architecture

```json
"Architecture": "amd64"
```

Image kis CPU architecture ke liye build hui hai, ye batata hai.

### B. OS

```json
"Os": "linux"
```

Image ka target operating system batata hai.

### C. Environment Variables

```json
"Env": [
  "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
]
```

Image ke default environment variables show karta hai.

### D. Entrypoint & Cmd

Ye batate hain ki container start hone par default executable aur arguments kya honge.

### E. Exposed Ports

Example:

```json
"ExposedPorts": {
  "3306/tcp": {}
}
```

Ye image metadata mein declared port show karta hai.

**Important:** `EXPOSE` port ko host par automatically publish nahi karta. Actual host port mapping ke liye `docker run -p` use karna hota hai.

### F. Layers

Docker images layered filesystem approach follow karti hain.

Image inspect mein RootFS layers ki information mil sakti hai.

Har layer ka digest identify karne mein help karta hai.

---

# 5. Different Images Inspect Karna

Ubuntu aur Fedora jaise base OS images:

```bash
docker image inspect ubuntu
docker image inspect fedora
```

MySQL jaise service image:

```bash
docker image inspect mysql
```

MySQL image inspect karne par additional configuration mil sakti hai:

- Declared port `3306/tcp`.
- Environment variables.
- Entrypoint.
- Default command.
- Volume declarations.
- Working directory.
- Architecture.
- OS.

Example conceptual configuration:

```text
ExposedPorts: 3306/tcp
Entrypoint: docker-entrypoint.sh
Cmd: mysqld
```

**Important Clarification:**

MySQL image inspect karne se ye confirm nahi hota ki MySQL server currently running hai.

Image sirf configuration/template provide karti hai. Actual service tab run hogi jab container start hoga aur process successfully execute karega.

---

# 6. Docker Run Command

## 6.1 Basic Syntax

```bash
docker run [OPTIONS] <IMAGE> [COMMAND]
```

Example:

```bash
docker run nginx
```

`docker run` command:

1. Image locally available hai ya nahi check karta hai.
2. Image unavailable hone par configured registry se pull karta hai.
3. New container create karta hai.
4. Container ka main process start karta hai.

**Important:** `docker run` existing stopped container ko restart nahi karta. Ye har invocation par naya container create karta hai.

Existing stopped container start karne ke liye:

```bash
docker start <container-name>
```

---

# 7. Foreground vs Background Container

## 7.1 Foreground Mode

Command:

```bash
docker run nginx
```

Is mode mein container ka output attached terminal par display hota hai.

Agar container ek long-running service hai, jaise Nginx, to terminal occupied rahega.

Terminal ko attach karne ka reason hai ki Docker container ke main process ka output foreground mein display kar raha hai.

## 7.2 Detached Mode (-d)

Agar container ko background mein run karna hai:

```bash
docker run -d nginx
```

`-d` ka meaning:

**Detached Mode**

Container background mein run hota hai aur terminal immediately control return kar deta hai.

Check:

```bash
docker ps
```

## 7.3 Port Mapping (-p)

Container ke andar chal rahi service ko host machine se access karne ke liye port mapping karte hain.

Syntax:

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT nginx
```

Example:

```bash
docker run -d -p 8080:80 nginx
```

Meaning:

| Port | Purpose |
|---|---|
| 8080 | Host machine port |
| 80 | Container port |

Browser:

```text
http://localhost:8080
```

Request flow:

```text
Browser
   |
   v
Host Port 8080
   |
   v
Docker Port Mapping
   |
   v
Container Port 80
   |
   v
Nginx
```

**Remote Server Note:**

Agar Docker remote EC2/Ubuntu server par chal raha hai, to browser se access karne ke liye:

```text
http://<PUBLIC-IP>:8080
```

Saath hi cloud firewall/security group aur OS firewall mein required inbound port allow hona chahiye.

Production mein port ko public internet ke liye open karne ke bajaye appropriate source IP restrictions aur reverse proxy use karna safer hai.

---

# 8. Custom Container Name (--name)

Docker default container names randomly generate kar sakta hai.

Agar custom name dena hai:

```bash
docker run -d \
  --name nginx-app \
  -p 8080:80 \
  nginx
```

Yahan:

- `-d` = Background execution.
- `--name nginx-app` = Custom container name.
- `-p 8080:80` = Port mapping.
- `nginx` = Image.

Container check:

```bash
docker ps
```

Ab container ko random name ke bajaye `nginx-app` se identify kar sakte hain.

**Naming Best Practice:** Container names meaningful rakho, jaise `product-api`, `postgres-db`, `nginx-lb`.

---

# 9. Docker Inspect – Container

Ab tak humne image inspect ki.

Lekin container ki information bhi inspect kar sakte hain.

Command:

```bash
docker inspect nginx-app
```

Output JSON format mein hota hai.

Important information:

| Field | Meaning |
|---|---|
| Id | Container ID |
| Name | Container name |
| Image | Associated image ID |
| State | Current container state |
| Path | Executed command |
| Args | Command arguments |
| RestartCount | Restart count |
| NetworkSettings | Network configuration |
| Ports | Port bindings |
| Mounts | Mounted volumes/bind mounts |
| Config | Container configuration |

### 9.1 Container State

Example:

```json
"State": {
  "Status": "running",
  "Running": true,
  "Paused": false,
  "Restarting": false,
  "ExitCode": 0
}
```

Isse container ka current state pata chalta hai.

### 9.2 Port Bindings

Example:

```json
"Ports": {
  "80/tcp": [
    {
      "HostPort": "8080"
    }
  ]
}
```

Isse host aur container port mapping inspect kar sakte hain.

### 9.3 IP Address

Container ka IP address network configuration mein mil sakta hai.

Full output bahut bada ho sakta hai, isliye formatted output useful hota hai.

## 9.4 Specific Information Using --format

Agar sirf IP address chahiye:

```bash
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' nginx-app
```

Agar container ka status chahiye:

```bash
docker inspect --format='{{.State.Status}}' nginx-app
```

Agar container ka image name chahiye:

```bash
docker inspect --format='{{.Config.Image}}' nginx-app
```

Agar published ports chahiye:

```bash
docker inspect --format='{{json .NetworkSettings.Ports}}' nginx-app
```

`--format` Go template syntax use karta hai. Isse complete JSON output ke bajaye required field extract kar sakte hain.

---

# 10. Interactive Container – Base OS Images

Nginx aur MySQL jaise services generally long-running processes hoti hain.

Lekin Ubuntu aur Fedora jaise base OS images ko interactive shell ke through run karna useful hota hai.

## 10.1 -it Options

Example:

```bash
docker run -it ubuntu bash
```

Meaning:

| Option | Purpose |
|---|---|
| `-i` | Standard input open rakhta hai |
| `-t` | Pseudo-terminal allocate karta hai |
| `bash` | Container ke andar Bash shell execute karta hai |

Ab hum directly Ubuntu container ke terminal mein aa jayenge.

Check OS:

```bash
cat /etc/os-release
```

Container se bahar aane ke liye:

```bash
exit
```

## 10.2 Interactive Container Exit Kyun Ho Jata Hai?

Container ka lifecycle uske main process se tied hota hai.

Jab `bash` main process exit hota hai, container bhi exit ho jata hai.

Ye expected behaviour hai.

---

# 11. Base OS Container Ko Background Mein Run Karna

Kabhi-kabhi hume Ubuntu/Fedora container background mein running rakhna hota hai, taaki baad mein uske andar enter kar sakein.

Example:

```bash
docker run -d \
  --name fedora-os \
  fedora \
  sleep infinity
```

Yahan `sleep infinity` ek long-running process hai jo container ko alive rakhta hai.

Ab container running rahega.

Check:

```bash
docker ps
```

Container ke andar enter karo:

```bash
docker exec -it fedora-os bash
```

Fedora mein shell verify karo:

```bash
cat /etc/os-release
```

Exit:

```bash
exit
```

**Important Technical Clarification:**

Sirf `-d` lagane se base OS container automatically alive nahi rehta.

Example:

```bash
docker run -d --name ubuntu-lab ubuntu
```

Agar image ka default command quickly exit ho gaya, to container bhi exit ho jayega.

Isliye long-running command, jaise `sleep infinity`, use ki ja sakti hai.

---

# 12. Docker Exec Command

## 12.1 Purpose

Agar container already running hai aur hume uske andar koi command execute karni hai, to `docker exec` use karte hain.

Syntax:

```bash
docker exec [OPTIONS] <container> <command>
```

Example:

```bash
docker exec -it fedora-os bash
```

Meaning:

- `exec` = Running container ke andar new process execute karo.
- `-i` = Standard input open rakho.
- `-t` = Terminal allocate karo.
- `fedora-os` = Target container.
- `bash` = Shell command.

Agar Bash available nahi hai, to:

```bash
docker exec -it fedora-os sh
```

**Important Difference:**

| Command | Purpose |
|---|---|
| `docker run -it` | New container create karke interactive shell start karna |
| `docker exec -it` | Existing running container ke andar new shell/process start karna |
| `docker start -ai` | Existing stopped container ko attached mode mein start karna |

---

# 13. Container Stop Aur Remove Karna

## 13.1 Docker Stop

Command:

```bash
docker stop fedora-os
```

Ye running container ko gracefully stop karne ki koshish karta hai.

Normally Docker:

1. Main process ko SIGTERM bhejta hai.
2. Graceful shutdown ke liye wait karta hai.
3. Timeout ke baad SIGKILL bhej sakta hai.

## 13.2 Docker Remove

Command:

```bash
docker rm fedora-os
```

Ye container ko remove karta hai.

**Important:** Running container ko normally directly remove nahi kar sakte. Pehle stop karna hota hai.

Alternative:

```bash
docker rm -f fedora-os
```

`-f` running container ko stop karke remove kar sakta hai.

## 13.3 Image Remove

Command:

```bash
docker rmi fedora
```

Alternative:

```bash
docker image rm fedora
```

Image ko remove karne se pehle us image ko reference karne wale containers ka status check karna chahiye.

Running container image ko use kar raha ho to removal fail ho sakta hai. Stopped container bhi image ko reference kar sakta hai.

Isliye:

```bash
docker ps -a
```

Sirf `docker ps` check karna sufficient nahi hai.

---

# 14. All Containers Remove Karna

Agar sabhi containers delete karne hain:

Pehle sab containers list karo:

```bash
docker ps -a
```

Stopped containers remove karne ke liye:

```bash
docker container prune
```

Confirmation ke baad Docker stopped containers remove karega.

Agar running aur stopped dono containers remove karne hain:

```bash
docker rm -f $(docker ps -aq)
```

Explanation:

| Command | Purpose |
|---|---|
| `docker ps -a` | All containers list karta hai |
| `-q` | Sirf container IDs return karta hai |
| `docker rm -f` | Containers forcefully remove karta hai |

**Warning:** Ye destructive command hai. Isse current Docker environment ke saare containers remove ho sakte hain.

Production server par bina verification ke kabhi execute mat karna.

---

# 15. All Images Remove Karna

Pehle images list karo:

```bash
docker images
```

Image IDs only:

```bash
docker images -q
```

Saari images remove karne ke liye:

```bash
docker rmi $(docker images -q)
```

Agar image references ya conflicts ki wajah se removal fail ho, to pehle related containers identify aur remove karne padenge.

Force option:

```bash
docker rmi -f $(docker images -q)
```

**Warning:** Force removal ka use carefully karo. Ye destructive operation hai aur required images ko bhi remove kar sakta hai.

Production environments mein blanket cleanup commands avoid karo.

### Safer Cleanup Commands

Unused resources identify karne ke liye:

```bash
docker system df
```

Unused images remove karne ke liye:

```bash
docker image prune
```

Unused containers, networks aur dangling build cache jaise resources clean karne ke liye:

```bash
docker system prune
```

Volumes ko remove karne ka option alag se available hota hai. `--volumes` use karne se pehle persistent data impact samajhna zaroori hai.

---

# 16. -it vs -d – Kab Kya Use Karein?

Ye Docker ke sabse important operational differences mein se ek hai.

| Scenario | Common Option |
|---|---|
| Interactive Ubuntu shell | `-it` |
| Interactive Fedora shell | `-it` |
| Nginx service | `-d` |
| HTTPD service | `-d` |
| MySQL service | `-d` |
| PostgreSQL service | `-d` |

### Interactive Example

```bash
docker run -it --name ubuntu-lab ubuntu bash
```

### Background Service Example

```bash
docker run -d \
  --name nginx-app \
  -p 8080:80 \
  nginx
```

**Important:** `-it` aur `-d` mutually exclusive concepts nahi hain. Kuch cases mein dono saath bhi use ho sakte hain. Lekin typical interactive shell aur background service use cases mein upar wala distinction convenient hai.

---

# 17. Docker Top Command

Agar hume container ke andar currently running processes dekhne hain:

```bash
docker top nginx-app
```

Ye container ke processes ka host-side process information display karta hai.

Example conceptual output:

```text
UID     PID     PPID     COMMAND
root    1234    1200     nginx: master process
root    1240    1234     nginx: worker process
```

Important:

- Process ID host perspective se show hoti hai.
- Container ke andar multiple processes ho sakte hain.
- Container stopped ho to `docker top` work nahi karega.

---

# 18. Docker Logs Command

Container ke logs dekhne ke liye:

```bash
docker logs nginx-app
```

Live logs follow karne ke liye:

```bash
docker logs -f nginx-app
```

Last 100 lines:

```bash
docker logs --tail 100 nginx-app
```

Recent logs with timestamps:

```bash
docker logs -t nginx-app
```

Last 50 lines continuously follow karne ke liye:

```bash
docker logs -f --tail 50 nginx-app
```

### Production Troubleshooting Use Case

Maan lo application container running hai, lekin API response nahi de raha.

Sabse pehle:

```bash
docker ps
```

Phir:

```bash
docker logs --tail 100 product-api
```

Logs se identify kar sakte ho:

- Database connection failure.
- Application startup exception.
- Port binding issue.
- Configuration error.
- Runtime exception.

**Important:** Docker logs wahi output show karte hain jo container process ke stdout/stderr par available hota hai, ya logging driver ke through accessible hota hai. Har application log automatically Docker logs mein nahi aata.

---

# 19. Docker Copy Command

Agar host machine aur container ke beech files copy karni hain, to:

```bash
docker cp
```

Ye command dono directions mein kaam karti hai.

1. Host to Container.
2. Container to Host.

## 19.1 Host to Container

Maan lo host machine par file hai:

```bash
echo "Hello from host" > new.txt
```

Ab container ke andar ek directory create karo:

```bash
docker exec -it fedora-os bash
```

Container ke andar:

```bash
mkdir -p /folder
exit
```

Ab host se container mein file copy karo:

```bash
docker cp new.txt fedora-os:/folder/
```

Verify:

```bash
docker exec -it fedora-os bash
```

Container ke andar:

```bash
cat /folder/new.txt
```

Expected output:

```text
Hello from host
```

## 19.2 Container to Host

Ab container ke andar file create karo:

```bash
docker exec -it fedora-os bash
```

Container ke andar:

```bash
echo "Hello from container" > /folder/new2.txt
exit
```

Host machine par copy karo:

```bash
docker cp fedora-os:/folder/new2.txt .
```

Verify:

```bash
cat new2.txt
```

Expected output:

```text
Hello from container
```

### Docker CP Syntax

Host to Container:

```bash
docker cp <host-path> <container-name>:<container-path>
```

Container to Host:

```bash
docker cp <container-name>:<container-path> <host-path>
```

**Important:** `docker cp` ke liye container ka running hona mandatory nahi hai. Stopped container se bhi files copy ki ja sakti hain.

---

# 20. Docker Run Automatically Pulls Missing Images

Ek important feature samjho.

Agar image local system mein available nahi hai:

```bash
docker run nginx
```

Docker default pull policy `missing` ke according image pull kar sakta hai aur phir container create/start karta hai.

Isliye separately:

```bash
docker pull nginx
docker run nginx
```

karna har baar mandatory nahi hai.

Explicit pull useful hota hai jab hume image ko pehle download karna ho, inspect karna ho ya planned deployment se pehle availability ensure karni ho.

**Important:** `docker run` ki default image pull behaviour aur `--pull` option alag concepts hain. Production mein image update policy deliberately choose karo.

---

# 21. Image Tags – Important Practical Example

Example:

```bash
docker pull nginx
```

Ye default `latest` tag use karta hai.

Equivalent:

```bash
docker pull nginx:latest
```

Specific version:

```bash
docker pull nginx:1.27
```

Similarly:

```bash
docker pull mysql:8.4
```

### CentOS Example

CentOS ke legacy images ke case mein unmaintained/default tags ki availability aur maintenance status different ho sakta hai.

Isliye:

```bash
docker pull centos:latest
```

har environment mein expected result de, ye assume nahi karna chahiye.

Specific legacy tag:

```bash
docker pull centos:7
```

Lekin CentOS Linux 7 end-of-life ho chuka hai. New production workload ke liye EOL OS image use nahi karni chahiye.

Aaj ke practical projects mein maintained base images select karna important hai.

---

# 22. Important Command Reference

| Command | Purpose |
|---|---|
| `docker pull ubuntu` | Image pull karna |
| `docker images` | Images list karna |
| `docker image inspect ubuntu` | Image details |
| `docker run nginx` | New container create/start |
| `docker run -d nginx` | Background container |
| `docker run -it ubuntu bash` | Interactive container |
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker inspect nginx-app` | Container details |
| `docker exec -it nginx-app sh` | Running container ke andar shell |
| `docker start nginx-app` | Existing stopped container start |
| `docker stop nginx-app` | Container stop |
| `docker rm nginx-app` | Container remove |
| `docker rm -f nginx-app` | Running/stopped container forcefully remove |
| `docker rmi nginx` | Image remove |
| `docker top nginx-app` | Container processes |
| `docker logs nginx-app` | Container logs |
| `docker cp file.txt nginx-app:/tmp/` | Host to container |
| `docker cp nginx-app:/tmp/file.txt .` | Container to host |

---

# 23. Practical Lab – Docker Operational Commands

Is practical ko step-by-step execute karna.

## Part A: Image Operations

- [ ] Ubuntu image pull karo.
- [ ] Fedora image pull karo.
- [ ] Nginx image pull karo.
- [ ] MySQL image pull karo.
- [ ] `docker images` execute karo.
- [ ] Ubuntu image inspect karo.
- [ ] MySQL image inspect karo.
- [ ] MySQL image ka declared port identify karo.

## Part B: Nginx Container

- [ ] Nginx container run karo.
- [ ] Container ko `nginx-lab` naam do.
- [ ] Background mode use karo.
- [ ] Host port 8080 ko container port 80 se map karo.
- [ ] `docker ps` execute karo.
- [ ] Browser ya curl se verify karo.
- [ ] `docker inspect nginx-lab` execute karo.
- [ ] Container IP aur state identify karo.

## Part C: Interactive Container

- [ ] Ubuntu interactive container run karo.
- [ ] `/etc/os-release` execute karo.
- [ ] Container se exit karo.
- [ ] Container status `docker ps -a` se check karo.
- [ ] Ek background Ubuntu container `sleep infinity` ke saath run karo.
- [ ] `docker exec -it` se uske andar enter karo.

## Part D: Troubleshooting Commands

- [ ] `docker top nginx-lab`
- [ ] `docker logs nginx-lab`
- [ ] `docker inspect nginx-lab`
- [ ] `docker stats`

## Part E: File Copy

- [ ] Host par `hello.txt` create karo.
- [ ] Container ke andar `/data` directory create karo.
- [ ] Host se container mein file copy karo.
- [ ] Container ke andar file verify karo.
- [ ] Container ke andar `result.txt` create karo.
- [ ] Container se host par file copy karo.
- [ ] Host par copied file verify karo.

## Part F: Cleanup

- [ ] Nginx container stop karo.
- [ ] Nginx container remove karo.
- [ ] Ubuntu lab containers stop/remove karo.
- [ ] Unused images identify karo.
- [ ] Required images hi cleanup karo.

---

# 24. Interview Questions

### Q1. What is the difference between docker pull and docker run?

**Answer:** `docker pull` downloads an image from a registry. `docker run` creates and starts a new container and can automatically pull the image if it is not available locally.

### Q2. What is the difference between docker run and docker start?

**Answer:** `docker run` creates a new container and starts it, whereas `docker start` starts an existing stopped container.

### Q3. What is the difference between -it and -d?

**Answer:** `-it` keeps standard input open and allocates a pseudo-terminal for interactive execution. `-d` runs a container in detached mode.

### Q4. What happens when the main process inside a container exits?

**Answer:** The container stops because its lifecycle is tied to its primary process.

### Q5. What is the difference between docker exec and docker run?

**Answer:** `docker run` creates a new container, while `docker exec` executes an additional process inside an already running container.

### Q6. What is the difference between docker stop and docker rm?

**Answer:** `docker stop` terminates a running container gracefully. `docker rm` removes a stopped container from Docker.

### Q7. Can we remove an image if a stopped container is using it?

**Answer:** Normally, Docker prevents image removal while a container references it, even if the container is stopped. The dependent container must be removed first, or an appropriate force operation must be considered.

### Q8. What is the difference between docker logs and docker top?

**Answer:** `docker logs` displays the container's available stdout/stderr logs, while `docker top` displays process information for a running container.

### Q9. Can docker cp work with a stopped container?

**Answer:** Yes. Docker can copy files to or from a stopped container.

### Q10. Does EXPOSE publish a container port to the host?

**Answer:** No. EXPOSE is image metadata. Host port publishing requires a port mapping such as `-p 8080:80`.

---

# 25. Final Mental Model

```text
             DOCKER OPERATIONS
                    |
          +---------+---------+
          |                   |
          v                   v
       IMAGES              CONTAINERS
          |                   |
     +----+----+       +------+------+
     |         |       |      |      |
     v         v       v      v      v
   pull     inspect   run   inspect logs
     |                  |      |
     v                  v      v
  images              exec   top
                        |
                 +------+------+
                 |             |
                 v             v
                cp          stop
                              |
                              v
                              rm

             IMAGE CLEANUP
                  |
                  v
                rmi
```

**Final takeaway:**

- Images are templates.
- Containers are running instances created from images.
- `docker run` creates a new container.
- `docker exec` enters an existing running container by executing another process.
- `docker logs` helps investigate application output.
- `docker top` helps inspect running processes.
- `docker cp` transfers files between host and container.
- `docker stop` stops a container.
- `docker rm` removes a container.
- `docker rmi` removes an image.
