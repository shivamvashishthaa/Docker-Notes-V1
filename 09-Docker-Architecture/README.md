# Docker Architecture – Client, Daemon, Registry & Docker Engine

## 1. Introduction to Docker Architecture

Jab hum command execute karte hain:

```bash
docker run nginx
```

Toh Docker kuch internal operations perform karta hai:

- Check karta hai ki Nginx image local machine par available hai ya nahi.
- Agar image available nahi hai, toh registry se download karta hai.
- Image se container create karta hai.
- Container ko start karta hai.
- Application ko run karta hai.

Ye saare operations internally kaise perform hote hain, isi ko Docker Architecture kehte hain.

### Docker Architecture ka purpose

Docker Architecture humein samjhata hai:

1. Docker internally kaise structured hai.
2. Docker ke kaun-kaun se components hain.
3. Components ek doosre ke saath kaise communicate karte hain.
4. Docker commands execute hone par internally kya hota hai.

---

## 2. Main Components of Docker Architecture

Docker architecture ke three important components hain:

1. Docker Client
2. Docker Daemon
3. Docker Registry

```text
          Docker Client
                |
                | Docker API Request
                v
          Docker Daemon
                |
         +------+------+
         |             |
         v             v
    Local Images   Containers
         |
         | Image Not Available
         v
    Docker Registry
       (Docker Hub)
```

Ab in teeno components ko detail mein samajhte hain.

---

## 3. Docker Client

Docker Client woh interface hai jiske through hum Docker ke saath interact karte hain.

Jab hum terminal mein Docker commands execute karte hain, toh hum Docker Client use kar rahe hote hain.

### Common Docker Client Commands

```bash
docker run nginx
docker build -t my-app .
docker pull nginx
docker push my-app
docker stop my-container
docker ps
```

### Docker Client ka role

- User se Docker commands receive karna.
- Docker Daemon ko requests send karna.
- Daemon se response receive karna.
- User ko command ka output show karna.

**Important:** Docker Client khud container create ya image build nahi karta. Woh request Docker Daemon tak pahunchata hai.

---

## 4. Docker Daemon (dockerd)

Docker Daemon Docker ka background service hai jo actual container management operations perform karta hai.

Linux par iska process generally `dockerd` hota hai.

### Docker Daemon ke responsibilities

1. Docker images build karna.
2. Containers create karna.
3. Containers start aur stop karna.
4. Images pull aur push karna.
5. Docker networks manage karna.
6. Docker volumes manage karna.

### Example

Jab hum command execute karte hain:

```bash
docker run nginx
```

Toh Docker Client request Docker Daemon ko send karta hai.

Daemon required operations perform karta hai aur command ka result Client ko return karta hai.

### Docker Daemon background mein run karta hai

Linux par check karne ke liye:

```bash
sudo systemctl status docker
```

Is command se Docker service ka current status check hota hai.

Daemon process check karne ke liye:

```bash
ps aux | grep dockerd
```

**Remember:** Docker Client = Interface, Docker Daemon = Background management service.

---

## 5. Docker Registry

Docker Registry ek storage service hai jahan Docker images store aur distribute hoti hain.

Isko GitHub se compare kar sakte hain:

| Git Ecosystem | Docker Ecosystem |
|---|---|
| GitHub / GitLab | Docker Hub / Other Registries |
| Source code repositories | Container image repositories |
| Git push | Docker push |
| Git pull | Docker pull |

### Popular Docker Registries

1. Docker Hub
2. Amazon Elastic Container Registry (ECR)
3. Google Artifact Registry
4. Azure Container Registry (ACR)
5. GitHub Container Registry (GHCR)

### Docker Hub

<https://hub.docker.com/>

Docker Hub ek popular public container image registry hai.

Example:

Nginx ki official image Docker Hub par available hai.

Jab hum execute karte hain:

```bash
docker pull nginx
```

Toh Docker Nginx image registry se download karta hai.

### Image Repository aur Registry mein difference

- Registry: Images store aur distribute karne wali service.
- Repository: Registry ke andar kisi particular image ka collection, jisme different tags/versions ho sakte hain.

Example:

```text
Docker Hub (Registry)
       |
       +---- nginx (Repository)
       |       |
       |       +---- latest
       |       +---- 1.27
       |
       +---- postgres (Repository)
       |       |
       |       +---- 17
       |
       +---- redis (Repository)
               |
               +---- latest
```

---

## 6. What Happens When We Run `docker run nginx`?

Ab teeno components ko combine karke complete workflow samajhte hain.

### Step 1: Docker Client Receives Command

User terminal mein command execute karta hai:

```bash
docker run nginx
```

Docker Client command receive karta hai aur Docker Daemon ko request send karta hai.

### Step 2: Docker Daemon Checks Local Image

Daemon check karta hai ki required Nginx image local image store mein available hai ya nahi.

```bash
docker images
```

Agar image available hai, toh registry se download karne ki zarurat nahi.

### Step 3: Image Not Available Locally

Agar image local system par available nahi hai, toh Docker Daemon configured registry se image pull karne ki koshish karta hai.

Default Docker Hub image reference:

```text
nginx
```

Iska default interpretation hota hai:

```text
docker.io/library/nginx:latest
```

Yahan:

- `docker.io`: Docker Hub registry.
- `library`: Official image namespace.
- `nginx`: Image repository.
- `latest`: Default tag.

### Step 4: Image Download

Docker Daemon registry se required image download karta hai.

Command:

```bash
docker pull nginx
```

### Step 5: Container Creation

Image available hone ke baad daemon us image se container create karta hai.

### Step 6: Container Starts

Container start hota hai aur application execute hoti hai.

### Complete Workflow

```text
       User Terminal
             |
             v
    docker run nginx
             |
             v
       Docker Client
             |
             v
       Docker Daemon
             |
             v
    Check Local Image
             |
       +-----+-----+
       |           |
       v           v
    Present     Not Present
       |           |
       |           v
       |      Docker Hub
       |           |
       |           v
       |      Pull Image
       |           |
       +-----+-----+
             |
             v
       Create Container
             |
             v
       Start Container
             |
             v
      Application Running
```

**Important clarification:** Docker image pull hone ke baad image local machine par available ho jaati hai. Container create aur start karna uske baad ke separate operations hain.

---

## 7. Docker Image vs Docker Container

Dono concepts ko clearly understand karna important hai.

| Docker Image | Docker Container |
|---|---|
| Static template | Image ka instantiated environment |
| Read-only image layers | Writable container layer bhi hoti hai |
| Container create karne ke liye use hoti hai | Application execute karta hai |
| Multiple containers create kar sakti hai | Individual execution instance |

### Programming Example

Java mein:

```java
class OrderService {

    void processOrder() {
        System.out.println("Order processed");
    }
}
```

Yahan class ko blueprint samajh sakte hain aur usse create hua object instance hai.

Similar conceptual comparison:

- Docker Image = Blueprint
- Docker Container = Instance

Note: Ye conceptual analogy hai; Java objects aur Docker containers internally same tarah work nahi karte.

---

## 8. What is Docker Engine?

Docker Engine Docker ka core containerization platform hai.

Ismein three important interfaces/components ko samajhna chahiye:

1. Docker Daemon (`dockerd`)
2. Docker REST API
3. Docker CLI

### Docker Daemon

Background service jo images, containers, networks aur volumes manage karti hai.

### Docker REST API

Client aur daemon ke beech communication ka API interface provide karti hai.

### Docker CLI

Command-line interface jiske through hum Docker commands execute karte hain.

```text
          Docker CLI
              |
              v
         Docker API
              |
              v
        Docker Daemon
              |
       +------+------+------+
       |             |      |
       v             v      v
     Images      Containers Networks
```

**Technical clarification:** Docker Engine ka architecture aur packaging implementation version ke hisaab se evolve hua hai. CLI ek separate client executable hai, aur Docker Engine API daemon expose karta hai. Isliye CLI ko daemon ke andar running component samajhna technically accurate nahi hoga.

---

## 9. Real-World Example – Docker in CI/CD Pipeline

Ab samajhte hain ki professional software development mein Docker Architecture kaise use hoti hai.

Suppose hum ek Spring Boot microservice develop kar rahe hain.

### Development Phase

Developer:

1. Application code likhta hai.
2. Dockerfile create karta hai.
3. Docker image build karta hai.
4. Image registry mein push karta hai.

Commands:

```bash
docker build -t my-order-service:v1 .
docker push my-order-service:v1
```

### CI/CD Phase

Jenkins automatically pipeline execute kar sakta hai:

```text
Developer
    |
    v
Git Repository
    |
    v
Jenkins Pipeline
    |
    v
Maven Build & Tests
    |
    v
Docker Image Build
    |
    v
Docker Registry
```

### Production Phase

Production server:

1. Registry se image pull karta hai.
2. Image se container create karta hai.
3. Container start karta hai.
4. Application users ke liye available hoti hai.

```text
       Docker Registry
              |
              | Pull Image
              v
       Production Server
              |
              v
        Docker Daemon
              |
              v
        Docker Container
              |
              v
        Spring Boot API
```

**Important:** Image registry mein store hoti hai, running container production server par execute hota hai.

---

## 10. Practical Commands – Docker Architecture

| Command | Purpose |
|---|---|
| `docker version` | Client aur Server version |
| `docker info` | Docker Engine information |
| `docker images` | Local images list |
| `docker pull nginx` | Registry se image pull |
| `docker run nginx` | Container create aur start |
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker image inspect nginx` | Image details |
| `docker inspect container_name` | Container details |
| `docker system info` | Docker system information |

### Client aur Server Information

```bash
docker version
```

Output mein Client aur Server sections dekh sakte hain.

Agar Client available hai lekin Server connection fail ho raha hai, toh Docker Daemon unavailable ho sakta hai ya connection configuration mein issue ho sakta hai.

### Docker Daemon Logs

Linux system par:

```bash
sudo journalctl -u docker -f
```

Ye Docker service ke live logs show karta hai.

---

## 11. Important Technical Clarifications

1. Docker Client aur Docker Daemon alag processes ho sakte hain.
2. Client aur Daemon same machine par hona compulsory nahi hai. Remote Docker Daemon se bhi connect kiya ja sakta hai.
3. Docker Daemon local image store check karta hai; image missing hone par configured registry se pull karta hai.
4. Docker Hub default registry hai, lekin Docker sirf Docker Hub tak limited nahi hai.
5. `docker run` image missing hone par normally pull attempt karta hai. `--pull` option se pull behavior control kiya ja sakta hai.
6. `docker run` container create aur start karta hai; image khud container nahi hoti.
7. Docker Engine aur container runtime ko same component nahi samajhna chahiye. Runtime layer mein containerd aur low-level OCI runtime jaise `runc` involved ho sakte hain.

---

## 12. Interview Questions & Answers

**Q1. What are the three main components of Docker Architecture?**

Docker Client, Docker Daemon, and Docker Registry.

**Q2. What is Docker Client?**

Docker Client is the command-line interface used to interact with Docker and send requests to the Docker Daemon.

**Q3. What is Docker Daemon?**

Docker Daemon is a background service responsible for managing Docker images, containers, networks, and volumes.

**Q4. What is Docker Registry?**

A Docker Registry is a service used to store and distribute container images.

**Q5. Where does Docker pull images from by default?**

Docker normally uses Docker Hub as its default registry when no other registry is specified.

**Q6. What happens when we execute `docker run nginx`?**

Docker Client sends a request to Docker Daemon. The daemon checks whether the image is locally available. If not, it pulls the image from the configured registry, creates a container, and starts it.

**Q7. What is Docker Engine?**

Docker Engine is the core platform responsible for building and running containers. Its architecture includes the Docker Daemon and Engine API, which can be accessed through Docker CLI and other clients.

**Q8. Can Docker Client communicate with a remote Docker Daemon?**

Yes. Docker Client can communicate with a remote daemon using a configured connection, such as SSH or a secured TCP endpoint.

**Q9. What is the difference between Docker Registry and Repository?**

A registry stores and distributes images, whereas a repository organizes a particular image and its versions/tags inside the registry.

**Q10. What happens if an image already exists locally?**

Docker can use the locally available image instead of downloading it again, subject to the requested image reference and pull policy.

---

## 13. Practical Checklist

- [ ] Understand Docker Client.
- [ ] Understand Docker Daemon.
- [ ] Understand Docker Registry.
- [ ] Understand Docker Hub.
- [ ] Understand local image lookup.
- [ ] Understand image pull workflow.
- [ ] Understand image vs container.
- [ ] Understand Docker Engine.
- [ ] Understand REST API communication.
- [ ] Understand Docker in CI/CD.
- [ ] Practice basic Docker commands.

---

## 14. Quick Revision Cheat Sheet

| Component | Responsibility |
|---|---|
| Docker Client | Commands send karta hai |
| Docker Daemon | Docker operations perform karta hai |
| Docker Registry | Images store/distribute karti hai |
| Docker Hub | Popular public image registry |
| Docker Image | Container ka template |
| Docker Container | Image ka execution instance |
| Docker REST API | Client-daemon communication |
| Docker Engine | Core containerization platform |

### Final Mental Model

Jab bhi hum Docker command execute karte hain:

- Client request bhejta hai.
- Daemon request process karta hai.
- Local image available na ho toh registry se pull karta hai.
- Image se container create hota hai.
- Container start hota hai aur application execute hoti hai.

**One-line takeaway:**

Docker Client commands bhejta hai, Docker Daemon unhe execute/manage karta hai aur Docker Registry images provide karti hai.
