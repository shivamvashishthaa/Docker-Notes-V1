# Docker Command Structure – Commands, Options & Arguments

## 1. Introduction

Docker seekhte waqt bahut saare commands dekhne ko milte hain:

- `docker run`
- `docker pull`
- `docker images`
- `docker ps`
- `docker stop`
- `docker rm`
- `docker rmi`

Kya in sabhi commands ko memorize karna zaroori hai?

**Answer: No.**

Agar Docker command ka basic structure samajh aa gaya, toh naye commands ko bhi easily understand kar sakte hain.

Docker command structure ke four main parts hain:

1. Docker
2. Command
3. Options
4. Arguments

---

## 2. Docker Command Structure

General syntax:

```bash
docker <command> [options] [arguments]
```

### 2.1 Docker

`docker` CLI ko batata hai ki Docker CLI ke through operation execute karna hai.

Example:

```bash
docker images
```

Yahan `docker` Docker CLI executable hai.

### 2.2 Command

Command batata hai ki Docker se kya operation perform karwana hai.

Examples:

| Command | Purpose |
|---|---|
| `run` | Container create aur start karna |
| `pull` | Image download karna |
| `build` | Image build karna |
| `ps` | Containers list karna |
| `start` | Existing stopped container start karna |
| `stop` | Running container stop karna |
| `rm` | Container remove karna |
| `rmi` | Image remove karna |

### 2.3 Options

Options command ke behaviour ko modify karte hain.

Common options:

| Option | Purpose |
|---|---|
| `-d` | Detached/background mode |
| `-p` | Port mapping |
| `--name` | Container ka custom name |
| `-it` | Interactive terminal |
| `-v` | Volume/bind mount configuration |

Example:

```bash
docker run -d nginx
```

- `docker`: CLI.
- `run`: Container create aur start.
- `-d`: Detached mode.
- `nginx`: Image argument.

### 2.4 Arguments

Arguments operation ke liye required ya optional input values hote hain.

Examples:

```bash
docker pull nginx
```

Yahan `nginx` image argument hai.

```bash
docker stop my-nginx
```

Yahan `my-nginx` container name argument hai.

```bash
docker build -t my-app:1.0 .
```

Yahan `my-app:1.0` image tag hai aur `.` build context path hai.

**Remember:** Arguments ka meaning command ke according change hota hai. Ye image name, container ID, container name, file path ya koi configuration value ho sakte hain.

---

## 3. Visualize the Command Structure

Example:

```bash
docker run -d -p 8001:80 --name nginx-container nginx
```

Breakdown:

| Part | Value | Meaning |
|---|---|---|
| Docker | `docker` | Docker CLI |
| Command | `run` | Container create/start |
| Option | `-d` | Background execution |
| Option | `-p` | Port mapping |
| Argument | `8001:80` | Host:Container port |
| Option | `--name` | Custom container name |
| Argument | `nginx-container` | Container name |
| Argument | `nginx` | Image name |

Is command ko samajhne ke baad tumhe poora command memorize karne ki zarurat nahi padegi.

---

## 4. Docker Commands Classification

Docker commands ko learning ke purpose se different categories mein samajh sakte hain.

### 4.1 Image Commands

Images ko manage karne ke liye use hote hain.

| Command | Purpose |
|---|---|
| `docker pull` | Image download |
| `docker images` | Images list |
| `docker build` | Image build |
| `docker rmi` | Image remove |
| `docker image inspect` | Image details |

Examples:

```bash
docker pull nginx
```

```bash
docker images
```

```bash
docker rmi nginx
```

### 4.2 Container Commands

Containers ko manage karne ke liye use hote hain.

| Command | Purpose |
|---|---|
| `docker run` | Create and start container |
| `docker ps` | Running containers list |
| `docker start` | Existing container start |
| `docker stop` | Container gracefully stop |
| `docker restart` | Container restart |
| `docker rm` | Container remove |
| `docker logs` | Container logs |
| `docker exec` | Running container ke andar command execute |

**Note:** Ye learning classification hai, Docker ki complete official command taxonomy nahi. Docker mein system, network, volume aur other resource commands bhi hain.

---

## 5. Practical: Check Docker Service

EC2 Ubuntu machine par SSH connect hone ke baad:

```bash
sudo systemctl status docker
```

Purpose:

- Docker service running hai ya nahi verify karna.
- Service status check karna.

Expected status:

```text
Active: active (running)
```

---

## 6. Practical: Docker Pull

Suppose humein Nginx image download karni hai.

```bash
docker pull nginx
```

Breakdown:

- `docker`: Docker CLI.
- `pull`: Image download operation.
- `nginx`: Image name.

### What happens internally?

1. Docker Engine local image store check karta hai.
2. Agar image available nahi hai toh configured registry se download karta hai.
3. Default registry generally Docker Hub hoti hai.
4. Image local machine par available ho jati hai.

### What if we execute it again?

```bash
docker pull nginx
```

Agar same tag ka image already up to date hai, toh Docker generally unnecessary download repeat nahi karega.

**Important:** `nginx` specify karne par default tag `latest` use hota hai. Production mein explicit version tag prefer karo.

Example:

```bash
docker pull nginx:1.28
```

---

## 7. Practical: List Docker Images

Command:

```bash
docker images
```

Alternative:

```bash
docker image ls
```

Output example:

```text
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    abc123         2 days ago     192MB
ubuntu       latest    xyz456         3 days ago     78MB
```

Important columns:

| Column | Meaning |
|---|---|
| REPOSITORY | Image name |
| TAG | Image version/tag |
| IMAGE ID | Unique image identifier |
| CREATED | Image creation time |
| SIZE | Image size |

---

## 8. Practical: Remove Docker Image

Image remove karne ke liye:

```bash
docker rmi ubuntu
```

Ya Image ID se:

```bash
docker rmi <IMAGE_ID>
```

Alternative command:

```bash
docker image rm ubuntu
```

### What if image is being used by a container?

Docker image remove karne se pehle check karta hai ki us image ko containers reference toh nahi kar rahe.

Agar koi existing container us image ko use kar raha hai, toh removal conflict aa sakta hai.

Example error:

```text
conflict: unable to delete image
because it is being used by a container
```

Yahan ek important concept samjho:

**Container stopped ho sakta hai, lekin uska reference image ke saath phir bhi exist karta hai.**

Sirf `docker ps` se check karna sufficient nahi hai, kyunki `docker ps` default mein sirf running containers show karta hai.

---

## 9. Practical: List All Containers

Running containers:

```bash
docker ps
```

All containers, including exited containers:

```bash
docker ps -a
```

Alternative:

```bash
docker container ls -a
```

Example output:

```text
CONTAINER ID   IMAGE    COMMAND    STATUS
abc123         nginx    nginx      Up 5 minutes
def456         ubuntu   bash       Exited (0)
ghi789         busybox  sh         Exited (0)
```

Yahan Ubuntu container exited hai, lekin remove nahi hua.

Isliye image abhi bhi referenced ho sakti hai.

---

## 10. Practical: Remove Docker Container

Container remove karne ke liye:

```bash
docker rm <container_id>
```

Container name se bhi remove kar sakte hain:

```bash
docker rm my-container
```

Example:

```bash
docker rm def456
```

Ab container remove ho jayega.

### Important Difference

| Command | Resource Removed |
|---|---|
| `docker rm` | Container |
| `docker rmi` | Image |

**Remember:**

- `rm` = Remove container.
- `rmi` = Remove image.

### Can we remove a running container?

Normally running container ko directly `docker rm` se remove nahi kar sakte.

Pehle stop karo:

```bash
docker stop my-container
docker rm my-container
```

Ya force removal:

```bash
docker rm -f my-container
```

Force removal running container ko stop karke remove kar sakta hai. Iska use carefully karo.

---

## 11. Practical: Run Nginx Container

Ab command structure ko use karke Nginx container run karte hain.

Basic command:

```bash
docker run nginx
```

Ye foreground mein container start karega.

Agar Nginx background mein run karna hai:

```bash
docker run -d nginx
```

### 11.1 What is -d?

`-d` ka meaning hai detached mode.

Container background mein run hota hai aur terminal par control wapas aa jata hai.

### 11.2 What is -p?

Port mapping ke liye:

```bash
docker run -d -p 8001:80 nginx
```

Port mapping syntax:

```text
HOST_PORT:CONTAINER_PORT
```

Is example mein:

- Host port: `8001`
- Container port: `80`
- Nginx container port: `80`

Browser request:

```text
http://<SERVER_PUBLIC_IP>:8001
```

Request flow:

```text
Browser
   |
   v
EC2 Host:8001
   |
   v
Docker Port Mapping
   |
   v
Nginx Container:80
   |
   v
Nginx Response
```

### 11.3 What is --name?

Docker automatically random container names generate kar sakta hai.

Lekin meaningful custom name dene ke liye:

```bash
docker run -d -p 8001:80 --name nginx-container nginx
```

Ab container ka name `nginx-container` hoga.

### 11.4 Run Another Nginx Container

```bash
docker run -d -p 8002:80 --name nginx-container-2 nginx
```

Ab do containers independently running honge.

| Container | Host Port | Container Port |
|---|---:|---:|
| nginx-container | 8001 | 80 |
| nginx-container-2 | 8002 | 80 |

Dono containers same image use kar sakte hain, lekin unke names aur host port mappings different hain.

---

## 12. Verify Containers

Command:

```bash
docker ps
```

Expected conceptual output:

```text
CONTAINER ID   IMAGE   PORTS                  NAMES
abc123         nginx   0.0.0.0:8001->80/tcp   nginx-container
def456         nginx   0.0.0.0:8002->80/tcp   nginx-container-2
```

Ab browser se verify karo:

```text
http://<SERVER_PUBLIC_IP>:8001
```

```text
http://<SERVER_PUBLIC_IP>:8002
```

Dono par Nginx welcome page expected hai.

### EC2 Security Group Configuration

EC2 instance par inbound rules mein required ports allow hone chahiye:

| Type | Port | Source |
|---|---:|---|
| Custom TCP | 8001 | Your IP |
| Custom TCP | 8002 | Your IP |

Public access ki zarurat na ho toh `0.0.0.0/0` use karne ke bajaye apna trusted IP allow karo.

**Important:** Docker port mapping aur AWS Security Group do separate network controls hain. Dono configure hone chahiye.

---

## 13. Complete Command Revision

| Command | Purpose |
|---|---|
| `docker pull nginx` | Nginx image download |
| `docker images` | Images list |
| `docker rmi nginx` | Image remove |
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker run nginx` | Container run |
| `docker run -d nginx` | Detached container |
| `docker run -d -p 8001:80 nginx` | Port mapping |
| `docker run -d --name web nginx` | Custom container name |
| `docker stop web` | Container stop |
| `docker start web` | Existing container start |
| `docker rm web` | Container remove |
| `docker logs web` | Container logs |

---

## 14. Important Technical Clarifications

### 14.1 Docker run vs Docker start

Ye dono same nahi hain.

```bash
docker run nginx
```

New container create karke start karta hai.

```bash
docker start existing-container
```

Pehle se created stopped container ko start karta hai.

### 14.2 Image vs Container

Image ek template hai.

Container us image se create hua execution instance hai.

Ek image se multiple containers create ho sakte hain.

### 14.3 Stopped Container Still Exists

Container exit hone ka matlab ye nahi ki container delete ho gaya.

```bash
docker ps -a
```

Is command se exited containers bhi dekh sakte hain.

### 14.4 Removing a Container Does Not Automatically Remove Its Image

`docker rm` container remove karta hai.

Image separately remove karne ke liye `docker rmi` use hota hai.

### 14.5 Latest Tag

Agar command mein tag specify nahi karte:

```bash
docker pull nginx
```

Toh Docker default `latest` tag resolve karta hai.

Production deployments mein explicit, controlled image versions use karna better hai.

---

## 15. Practical Checklist

- [ ] Docker service status verify kiya.
- [ ] `docker pull nginx` execute kiya.
- [ ] `docker images` se image verify ki.
- [ ] `docker ps` aur `docker ps -a` ka difference samjha.
- [ ] Container ID se container remove kiya.
- [ ] Image ID se image remove ki.
- [ ] `docker run -d` execute kiya.
- [ ] `-p` se port mapping ki.
- [ ] `--name` se custom container name diya.
- [ ] Do Nginx containers different host ports par run kiye.
- [ ] Browser se dono containers verify kiye.

---

## 16. Final Mental Model

```text
Docker Command
      |
      v
docker <command> [options] [arguments]
      |
      v
Docker CLI
      |
      v
Docker Engine
      |
      +------------------+
      |                  |
      v                  v
   Images             Containers
      |                  |
   pull/build          run/start
   images              ps/stop
   rmi                 logs/rm
```

**Core learning:** Docker commands memorize karne ki jagah unka structure aur resource relationships samjho. Isse troubleshooting aur production command writing dono easy ho jayenge.

---

## 17. Homework

Agar tumhe Ubuntu image ka container run karna hai, toh command ka structure use karke command likho.

Requirements:

1. Image: `ubuntu`
2. Container name: `ubuntu-lab`
3. Detached mode nahi, interactive terminal.
4. Container ke andar Bash shell open karni hai.

Apni command likho aur explain karo ki har option ka kya purpose hai.
