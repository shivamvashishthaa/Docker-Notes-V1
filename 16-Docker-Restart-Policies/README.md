# Docker Restart Policies

## 1. Introduction to Restart Policies

Imagine karo ki tumne ek application Docker container ke andar production server par deploy ki hai.

Kuch time baad application crash ho jaati hai aur container `Exited` state mein chala jaata hai.

Ab important question hai:

**Kya Docker ko automatically container restart kar dena chahiye ya manually restart karna chahiye?**

Isi problem ko handle karne ke liye Docker mein **Restart Policies** hoti hain.

### Restart Policy kya hoti hai?

Restart Policies predefined rules hain jo Docker ko batati hain ki kisi container ke stop ya fail hone par uske saath kya behaviour hona chahiye.

Ye define karti hain:

- Application crash hone par container restart hoga ya nahi.
- Docker daemon restart hone par container ka kya behaviour hoga.
- Docker host reboot hone par container automatically start hoga ya nahi.
- Container ko manually stop karne par Docker kya karega.
- Failure hone par Docker kitni baar restart attempt karega.

### Basic Syntax

```bash
docker run --restart <policy> <image>
```

Example:

```bash
docker run -d \
  --name nginx-app \
  --restart unless-stopped \
  nginx
```

Explanation:

- `docker run`: Naya container create aur start karta hai.
- `-d`: Container ko detached/background mode mein run karta hai.
- `--name nginx-app`: Container ka naam set karta hai.
- `--restart unless-stopped`: Restart policy configure karta hai.
- `nginx`: Docker image.

**Important:** Restart policy `docker run` ke through set ki ja sakti hai. Existing container ki restart policy ko `docker update` se bhi change kar sakte hain.

```bash
docker update --restart unless-stopped nginx-app
```

Iska matlab ye nahi ki running container par policy apply nahi ho sakti. Existing container ko recreate karna compulsory nahi hai.

---

## 2. Why Do We Need Restart Policies?

Production environment mein application availability bahut important hoti hai.

Agar container crash hone ke baad manually restart karna pade, toh downtime badh sakta hai.

Restart policies ke important benefits:

### 2.1 Automatic Recovery

Agar application kisi unexpected error ki wajah se crash ho jaati hai, Docker configured policy ke according container ko restart kar sakta hai.

Example:

```text
Application Running
       |
       v
Application Crashes
       |
       v
Container Exits
       |
       v
Docker Restart Policy
       |
       v
Container Starts Again
```

### 2.2 High Availability

Web servers, APIs aur backend services ko continuously available rakhne mein help milti hai.

Lekin yaad rakho:

Restart policy high availability ka complete solution nahi hai. Ye sirf container restart karne ki capability provide karti hai.

### 2.3 Reduce Manual Intervention

Har failure ke baad administrator ko manually container restart karne ki zarurat kam ho jaati hai.

### 2.4 Recovery After System Reboot

Agar Docker host restart ya reboot hota hai, toh configured restart policy ke according eligible containers automatically start ho sakte hain.

### 2.5 Production Stability

Unexpected process failures ke baad automatic restart se service recovery improve ho sakti hai.

**Important Technical Clarification:**

Restart policy container ko restart kar sakti hai, lekin ye ensure nahi karti ki application successfully kaam bhi karegi.

Agar application ke andar continuously koi bug hai, toh container repeatedly crash aur restart ho sakta hai. Is situation ko restart loop kaha ja sakta hai.

---

## 3. Types of Docker Restart Policies

Docker mein four restart policies hoti hain:

| Policy | Behaviour |
|---|---|
| `no` | Automatically restart nahi karta |
| `always` | Container ko automatically restart karta hai |
| `unless-stopped` | Restart karta hai, except when manually stopped |
| `on-failure` | Non-zero exit code par restart karta hai |

Default restart policy:

```bash
no
```

Agar tum koi restart policy specify nahi karte, toh Docker `no` policy use karta hai.

---

## 4. Restart Policy – no

### Meaning

`no` Docker ki default restart policy hai.

Iska matlab Docker container ko automatically restart nahi karega.

Example:

```bash
docker run -d \
  --name nginx-no \
  --restart no \
  nginx
```

### Behaviour

| Situation | Behaviour |
|---|---|
| Container crashes | Automatically restart nahi hoga |
| Container exits normally | Restart nahi hoga |
| Docker daemon restarts | Automatically restart nahi hoga |
| Docker host reboots | Automatically restart nahi hoga |
| Container manually stopped | Stopped hi rahega |

Agar container stop ho jaata hai, toh manually start karna padega:

```bash
docker start nginx-no
```

### Use Cases

- Testing environments
- Debugging containers
- Temporary containers
- Short-lived tasks
- One-time commands

### Production Perspective

Critical production services ke liye `no` generally suitable nahi hota, kyunki unexpected failure ke baad automatic recovery nahi hoti.

---

## 5. Restart Policy – always

### Meaning

`always` policy Docker ko container automatically restart karne ke liye instruct karti hai.

Example:

```bash
docker run -d \
  --name nginx-always \
  --restart always \
  nginx
```

### Behaviour

| Situation | Behaviour |
|---|---|
| Container crashes | Restart hoga |
| Application non-zero exit code deti hai | Restart hoga |
| Application successfully exit karti hai | Restart hoga |
| Docker daemon restarts | Container restart hoga |
| Docker host reboots | Container restart hoga |
| Container manually stopped | Immediately restart nahi hota, lekin Docker daemon restart hone par dobara start ho sakta hai |

### Important Example

Suppose administrator manually container stop karta hai:

```bash
docker stop nginx-always
```

Container stopped state mein rahega.

Lekin agar baad mein Docker daemon restart hota hai, toh `always` policy ki wajah se container dobara start ho sakta hai.

### Use Cases

- Critical infrastructure services
- Web servers
- API servers
- Backend services
- Microservices
- Aise services jinko continuously available rakhna important hai

**Important:** `always` ka matlab ye nahi hai ki Docker container ko har situation mein bina kisi delay ya limitation ke restart kar dega. Docker restart backoff behaviour use karta hai aur daemon/host availability bhi matter karti hai.

---

## 6. Restart Policy – unless-stopped

### Meaning

`unless-stopped` policy `always` ke similar hai, lekin ek important difference hai.

Agar administrator container ko manually stop kar deta hai, toh Docker us container ko automatically restart nahi karega, even after Docker daemon restart or host reboot.

Example:

```bash
docker run -d \
  --name nginx-unless \
  --restart unless-stopped \
  nginx
```

### Behaviour

| Situation | Behaviour |
|---|---|
| Container crashes | Restart hoga |
| Application exits with error | Restart hoga |
| Docker daemon restarts | Restart hoga, if it was not manually stopped |
| Docker host reboots | Restart hoga, if it was not manually stopped |
| Container manually stopped | Stopped hi rahega |

### Practical Example

Suppose production server par Nginx running hai.

Administrator maintenance ke liye container stop karta hai:

```bash
docker stop nginx-unless
```

Ab container stopped state mein rahega.

Agar Docker daemon restart hota hai ya host reboot hota hai, toh bhi Docker is manually stopped container ko automatically start nahi karega.

Jab administrator manually start karega:

```bash
docker start nginx-unless
```

Toh container phir se running ho jayega.

### Use Cases

- Production web applications
- Internal services
- Long-running backend services
- Aise containers jinke liye automatic recovery bhi chahiye aur manual control bhi

### Why Do Many Engineers Prefer It?

Is policy mein automatic recovery aur administrator ka manual control dono milte hain.

---

## 7. Difference Between always and unless-stopped

Ye dono policies similar hain, lekin manually stopped container ke case mein difference aata hai.

| Scenario | always | unless-stopped |
|---|---|---|
| Application crashes | Restart | Restart |
| Docker daemon restarts | Restart | Restart, unless manually stopped |
| Host reboots | Restart | Restart, unless manually stopped |
| Manually stopped during runtime | Stopped | Stopped |
| Daemon restart after manual stop | Start again | Stopped hi rahega |

### Easy Example

Imagine karo tumhare paas ek production Nginx container hai.

**Case 1: `always`**

```bash
docker run -d \
  --name nginx-app \
  --restart always \
  nginx
```

Administrator ne container stop kiya. Filhaal container stopped rahega. Lekin Docker daemon restart hone par Docker ise dobara start kar sakta hai.

**Case 2: `unless-stopped`**

```bash
docker run -d \
  --name nginx-app \
  --restart unless-stopped \
  nginx
```

Administrator ne container stop kiya. Ab Docker daemon restart ya system reboot hone par bhi container stopped hi rahega.

**Remember:**

- `always` = Automatically restart, including after a daemon restart even if previously manually stopped.
- `unless-stopped` = Automatically restart unless it was intentionally stopped.

---

## 8. Restart Policy – on-failure

### Meaning

`on-failure` policy tab container ko restart karti hai jab container ka main process non-zero exit code ke saath terminate hota hai.

Example:

```bash
docker run -d \
  --name worker-app \
  --restart on-failure \
  ubuntu
```

Is example mein Ubuntu container ke default command ko consider karna important hai. Agar main process immediately exit ho jaata hai, toh container restart attempts ho sakte hain.

### Exit Codes

Generally:

| Exit Code | Meaning |
|---|---|
| `0` | Successful execution |
| Non-zero, e.g. `1` | Error/failure |

Example:

```bash
docker ps -a
```

Possible output:

```text
CONTAINER ID   IMAGE   STATUS
abc123         ubuntu  Exited (0)
def456         ubuntu  Exited (1)
```

Interpretation:

- `Exited (0)`: Main process successfully complete hua.
- `Exited (1)`: Main process error ke saath exit hua.

`on-failure` policy non-zero exit code par restart attempt karegi.

### Important Behaviour

| Situation | Behaviour |
|---|---|
| Container exits with code 0 | Restart nahi hoga |
| Container exits with non-zero code | Restart hoga |
| Container manually stopped | Restart nahi hoga |
| Docker daemon restarts | `on-failure` ke basis par automatically restart nahi hota |
| Host reboots | `on-failure` ke basis par automatically restart nahi hota |

**Important Technical Clarification:**

`on-failure` policy ko `always` ya `unless-stopped` ki tarah daemon/host reboot ke baad automatic startup policy nahi samajhna chahiye. Iska primary purpose non-zero exit status par restart attempts karna hai.

---

## 9. Retry Limit in on-failure

Docker `on-failure` policy mein maximum restart attempts configure karne ka option provide karta hai.

Syntax:

```bash
--restart on-failure:<maximum-retries>
```

Example:

```bash
docker run -d \
  --name worker-app \
  --restart on-failure:3 \
  ubuntu
```

Iska meaning:

- Container non-zero exit code ke saath fail hota hai.
- Docker restart attempt karta hai.
- Maximum 3 restart attempts allow kiye jaate hain.
- Limit exhaust hone ke baad Docker further automatic restart attempts nahi karta.

### Retry Limit Without a Number

```bash
docker run -d \
  --name worker-app \
  --restart on-failure \
  ubuntu
```

Is case mein non-zero exit ke baad Docker retry attempts karta rahega, subject to Docker's restart backoff behaviour.

### Use Cases

- Batch jobs
- Background workers
- Data processing jobs
- CI/CD tasks
- Temporary processing services

**Important:** Retry limit ka matlab total container executions ki exact count nahi hai. Ye additional restart attempts ki maximum count specify karta hai.

---

## 10. Restart Policy Comparison – Quick Reference

| Feature | no | always | unless-stopped | on-failure |
|---|---|---|---|---|
| Default policy | Yes | No | No | No |
| Restart after crash | No | Yes | Yes | Non-zero exit only |
| Restart after successful exit | No | Yes | Yes | No |
| Restart after daemon restart | No | Yes | Yes, unless manually stopped | Not automatically based on this policy |
| Restart after host reboot | No | Yes | Yes, unless manually stopped | Not automatically based on this policy |
| Manual stop respected after daemon restart | Yes | No | Yes | Yes |
| Retry limit supported | No | No | No | Yes |

---

## 11. Best Practices for Production

### 11.1 Avoid Default `no` for Critical Production Services

Default policy automatic recovery provide nahi karti.

Agar service ko continuously available rakhna hai, toh requirement ke according restart policy select karo.

### 11.2 Prefer `unless-stopped` for Many Long-Running Services

Example:

```bash
docker run -d \
  --name product-api \
  --restart unless-stopped \
  product-api:1.0
```

Isse automatic recovery milti hai aur administrator intentionally service stop kar sakta hai.

### 11.3 Use `always` When the Service Must Start Again

Agar service ko Docker daemon restart ke baad bhi start karna hai, even if it was previously manually stopped, toh `always` useful hai.

### 11.4 Use `on-failure` for Retry-Oriented Workloads

Example:

```bash
docker run -d \
  --name data-worker \
  --restart on-failure:3 \
  data-worker:1.0
```

Ye non-zero exit ke baad limited restart attempts provide karta hai.

### 11.5 Monitor Restart Loops

Agar application repeatedly crash ho rahi hai, toh sirf restart policy change karne se problem solve nahi hogi.

Useful commands:

```bash
docker ps -a
docker logs data-worker
docker inspect data-worker
```

Check karo:

- Application logs
- Exit code
- Container state
- Restart count
- Memory/CPU usage
- External dependencies

---

## 12. Important Technical Clarifications

### 12.1 Restart Policy Does Not Mean Health Check

Restart policy aur Docker HEALTHCHECK do different concepts hain.

- Restart policy: Container ke main process ke exit hone par restart behaviour decide karti hai.
- HEALTHCHECK: Container ke andar application/service ki health check karti hai.

Agar container running hai lekin application internally unhealthy hai, toh Docker restart policy automatically usse restart nahi karti.

### 12.2 Restart Policy Does Not Fix Application Bugs

Suppose application har baar startup ke baad database connection failure ki wajah se crash ho rahi hai.

Docker repeatedly restart kar sakta hai, lekin database connection issue solve nahi karega.

Root cause investigate karna zaroori hai.

### 12.3 Docker Restart Policy vs Kubernetes

Docker restart policies ka concept Kubernetes mein bhi important hai, lekin dono ki configuration aur semantics identical nahi hain.

Kubernetes Pod mein `restartPolicy` ke supported values:

- `Always`
- `OnFailure`
- `Never`

Kubernetes mein `UnlessStopped` naam ki Pod restart policy nahi hoti.

### 12.4 Restart Policy vs Container Orchestration

Docker restart policy ek single-host container lifecycle feature hai.

Ye automatically:

- Multiple hosts ke beech container move nahi karti.
- Failed server ki jagah doosre server par container schedule nahi karti.
- Load balancing configure nahi karti.
- Application bugs fix nahi karti.

Ye responsibilities container orchestration platforms jaise Kubernetes ke broader control plane ka part hain.

---

## 13. Practical Command Cheat Sheet

### Container with default policy

```bash
docker run -d --name app-no nginx
```

### Container with always policy

```bash
docker run -d --name app-always --restart always nginx
```

### Container with unless-stopped policy

```bash
docker run -d --name app-unless --restart unless-stopped nginx
```

### Container with on-failure policy

```bash
docker run -d --name app-failure --restart on-failure nginx
```

### Container with retry limit

```bash
docker run -d --name app-retry --restart on-failure:3 nginx
```

### Update existing container policy

```bash
docker update --restart unless-stopped app-no
```

### Inspect container restart configuration

```bash
docker inspect app-always
```

Specific restart policy dekhne ke liye:

```bash
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' app-always
```

### Check container status

```bash
docker ps -a
```

### Check container logs

```bash
docker logs app-always
```

### Check restart count

```bash
docker inspect -f '{{.RestartCount}}' app-always
```

---

## 14. Practical Learning Checklist

- [ ] Restart policy ka purpose samajhna.
- [ ] Default `no` policy samajhna.
- [ ] `always` ka behaviour samajhna.
- [ ] `unless-stopped` ka behaviour samajhna.
- [ ] `always` vs `unless-stopped` ka difference samajhna.
- [ ] `on-failure` ka exit-code behaviour samajhna.
- [ ] `on-failure:3` retry limit samajhna.
- [ ] `docker inspect` se restart policy verify karna.
- [ ] Existing container par `docker update` use karna.
- [ ] Docker daemon restart aur host reboot ke scenarios test karna.
- [ ] Docker restart policy aur Kubernetes restart policy ka difference samajhna.

---

## 15. Interview Questions

**Q1. What is a Docker restart policy?**

A Docker restart policy defines how Docker should handle a container when its main process exits or fails. It helps automate container recovery based on the configured policy.

**Q2. What is the default Docker restart policy?**

The default restart policy is `no`, which means Docker does not automatically restart the container.

**Q3. What is the difference between `always` and `unless-stopped`?**

Both restart containers automatically after failures. However, `always` can restart a manually stopped container after a Docker daemon restart, whereas `unless-stopped` respects the manual stop decision.

**Q4. What is the purpose of `on-failure`?**

It restarts a container when its main process exits with a non-zero exit code.

**Q5. How do you limit restart attempts?**

```bash
docker run -d --restart on-failure:3 nginx
```

This configures a maximum of three automatic restart attempts after failures.

**Q6. Can we change the restart policy of an existing container?**

Yes. We can use:

```bash
docker update --restart unless-stopped container-name
```

**Q7. Does Docker restart policy guarantee application availability?**

No. It only manages container restart behaviour. It does not fix application bugs, guarantee dependency availability, or provide complete high availability.

**Q8. Does Docker restart an unhealthy but still running container automatically?**

Not just because it is unhealthy. A Docker HEALTHCHECK reports health status; restart policies primarily respond to the main process exiting.

---

## 16. Final Mental Model

Restart policy ko ek instruction samjho jo Docker ko batati hai ki container exit hone ke baad kya karna hai.

```text
                  Container
                      |
                Main Process Exits
                      |
             Restart Policy Check
                      |
       +--------------+--------------+
       |              |              |
       no           always       unless-stopped
       |              |              |
   No restart     Restart       Restart unless
                                 manually stopped

                      |
                 on-failure
                      |
              Check Exit Code
                      |
              +-------+-------+
              |               |
           Exit 0          Non-zero
              |               |
          No restart       Restart
                          (retry limit)
```

**One-line revision:**

- `no` = Never automatically restart.
- `always` = Always try to restart.
- `unless-stopped` = Restart unless intentionally stopped.
- `on-failure` = Restart only after a non-zero exit.

---

## 17. Next Topic – Practical Hands-on

Next practical session mein hum in four policies ko actual Docker containers par test karenge.

Hum verify karenge:

1. Container crash hone par kya hota hai?
2. Container manually stop karne par kya hota hai?
3. Docker daemon restart hone par kya hota hai?
4. Host reboot hone par kya hota hai?
5. `on-failure:3` ka retry limit kaise work karta hai?
6. `docker inspect` se policy aur restart count kaise check karte hain?

**Mentor Checkpoint:**

Ek production API container `unless-stopped` policy ke saath running hai. Administrator maintenance ke liye use manually stop karta hai. Kuch der baad Docker daemon restart hota hai.

**Question:** Kya container automatically start hoga? Apna answer aur reason explain karo.

Practical hands-on se pehle ye behaviour clearly samajhna important hai.
