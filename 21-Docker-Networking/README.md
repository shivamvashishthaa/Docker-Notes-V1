# Docker Networking – Container Communication, Port Mapping & Network Types

## 1. Docker Networking Kya Hai?

Docker Networking ek mechanism hai jo Docker containers ko ek doosre ke saath, host machine ke saath aur external networks/internet ke saath communicate karne ki facility provide karta hai.

Maan lo tumne ek Nginx container run kiya hai.

Container running hai, lekin jab tum browser mein host IP aur port access karte ho, toh application open nahi hoti.

Iska reason ho sakta hai ki required port mapping configured nahi hai.

Yahan Docker Networking ka role aata hai.

### Docker Networking Ke Through Communication

Docker networking mainly ye communication enable karta hai:

1. Container → Internet
2. Container → Host Machine
3. Container → Another Container
4. External Client → Container Application (published port ke through)

Example architecture:

```text
                 INTERNET
                    |
                    |
              HOST MACHINE
                    |
             Docker Networking
                    |
          ┌─────────┴─────────┐
          |                   |
          v                   v
    Nginx Container     Java Container
          |                   |
          └─────────┬─────────┘
                    |
                PostgreSQL
                 Container
```

---

## 2. Docker Networking Ki Zarurat Kyun Hai?

By default Docker containers isolated environments mein run karte hain.

Isolation ka matlab ye nahi hai ki containers kabhi communicate nahi kar sakte. Matlab ye hai ki communication Docker ke configured networking rules ke according hota hai.

Docker networking ki zarurat mainly teen situations mein hoti hai.

### 2.1 Application Ko External World Se Access Karna

Maan lo tumne Nginx container run kiya.

Nginx container ke andar port 80 par listen kar raha hai.

Lekin host machine se browser mein application access karne ke liye port publish karna hoga.

### 2.2 Microservices Communication

Maan lo tumhari application mein:

- User Service
- Product Service
- Order Service
- Payment Service

hain.

Order Service ko Payment Service se communicate karna hai.

Docker networking containers ke beech communication enable kar sakta hai.

### 2.3 Container-to-Container Communication

Maan lo tumhare paas:
- Spring Boot container
- PostgreSQL container

hain.

Spring Boot application ko PostgreSQL database se connect karna hai.

Dono containers ko appropriate network connectivity deni hogi.

---

## 3. Docker Ka Default Networking Behaviour

Linux Docker Engine par default bridge network available hota hai.

Jab tum normal command execute karte ho:

```bash
docker run -d --name nginx-server nginx
```

Docker generally:

1. Nginx image check karta hai.
2. Container create karta hai.
3. Container ko default bridge network se connect karta hai.
4. Container ko private IP address assign karta hai.
5. Nginx process start karta hai.

Ab Nginx container ke andar port 80 par listen kar raha hai.

Lekin host machine ka port 80 automatically container ke port 80 se map nahi hota.

Isliye browser se directly `localhost:80` access karna guaranteed nahi hai.

### Important Difference

- Container ke andar service listen karna alag baat hai.
- Host par port publish karna alag baat hai.

Isi concept ko samajhne ke liye port mapping important hai.

---

## 4. Docker Port Mapping – `-p` Flag

Port mapping ka use host machine ke port ko container ke port se connect karne ke liye hota hai.

### Syntax

```bash
docker run -d -p <HOST_PORT>:<CONTAINER_PORT> nginx
```

Example:

```bash
docker run -d \
  --name nginx-server \
  -p 8080:80 \
  nginx
```

Iska meaning:

| Port | Meaning |
|---|---|
| `8080` | Host machine ka port |
| `80` | Container ka port |

### Internally Kya Hoga?

```text
          WEB BROWSER
               |
               |
       http://localhost:8080
               |
               v
        HOST MACHINE
          Port 8080
               |
               |
        Docker Port Mapping
               |
               v
        NGINX CONTAINER
            Port 80
               |
               v
          Nginx Server
```

Ab browser mein open karo:

```text
http://localhost:8080
```

Request host ke port 8080 se container ke port 80 tak forward hogi.

### Port Mapping Ke Important Points

**1. Host port aur container port same hona zaroori nahi hai.**

Example:

```bash
docker run -d -p 9090:80 nginx
```

Host port 9090 hai, container port 80.

**2. Host port available hona chahiye.**

Agar host port 8080 pehle se kisi process ne occupy kar rakha hai, toh Docker port binding fail ho sakti hai.

**3. `EXPOSE` aur `-p` different hain.**

Dockerfile mein:

```dockerfile
EXPOSE 80
```

likhne se host port automatically publish nahi hota.

Actual publishing:

```bash
docker run -d -p 8080:80 nginx
```

se hoti hai.

**4. Specific host interface par port publish kar sakte hain.**

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
```

Is example mein port sirf host ke loopback interface par publish hota hai.

Default:

```bash
-p 8080:80
```

generally host ke sabhi interfaces par port publish karta hai.

Production mein unnecessary public exposure avoid karna chahiye.

---

## 5. Docker Network Ke Types

Docker mein commonly ye network drivers samajhne zaroori hain:

1. Bridge
2. Host
3. None

Iske alawa Overlay aur Macvlan jaise drivers bhi available hain, jinhe later advanced networking mein cover karenge.

---

## 6. Bridge Network

<badge color="success">Most commonly used</badge>

Bridge Docker ka default network driver hai.

Jab tum Linux Docker Engine par normal container create karte ho aur koi network specify nahi karte, toh container generally default bridge network use karta hai.

### Bridge Network Kya Karta Hai?

- Containers ko private network provide karta hai.
- Containers ko IP addresses assign karta hai.
- Network-connected containers ke beech communication enable karta hai.
- Host se published ports ke through access allow karta hai.
- Network isolation provide karta hai.

### Default Bridge Network

Docker automatically `bridge` naam ka default network provide karta hai.

Check karne ke liye:

```bash
docker network ls
```

Example output:

```text
NETWORK ID     NAME      DRIVER
abc123         bridge    bridge
def456         host      host
ghi789         none      null
```

Default bridge inspect karna:

```bash
docker network inspect bridge
```

### Default Bridge Ki Important Limitation

Default bridge network par containers generally IP address ke through communicate kar sakte hain.

Lekin automatic container-name-based DNS discovery default bridge par generally available nahi hoti.

Isi problem ko solve karne ke liye custom bridge network useful hai.

---

## 7. Host Network

Host network mein container host machine ka network namespace directly share karta hai.

Command:

```bash
docker run -d \
  --name nginx-host \
  --network host \
  nginx
```

### Host Network Ka Behaviour

Normal bridge network:

```text
HOST MACHINE
    |
    | Port Mapping
    |
    v
CONTAINER
 Separate Network Namespace
```

Host network:

```text
       HOST MACHINE
       Network Stack
             |
             |
       CONTAINER
       Shares Host
       Network Namespace
```

### Host Network Ki Characteristics

- Container host ka network namespace share karta hai.
- Separate container network IP generally nahi hota.
- Traditional port publishing ki zarurat nahi hoti.
- Host ke ports directly use hote hain.
- Network isolation kam ho jaati hai.

### Example

Agar Nginx container port 80 par listen kar raha hai aur host network use kar raha hai, toh application host ke port 80 par accessible ho sakti hai.

Lekin agar host par port 80 already occupied hai, toh conflict ho sakta hai.

**Important:** Host network ka behaviour operating system aur Docker environment par depend karta hai. Linux par iska direct namespace-sharing behaviour clear hota hai. Docker Desktop mein host networking implementation different ho sakti hai.

Use cases:
- Special networking requirements.
- Network performance-sensitive workloads.
- Aise applications jinhe host networking directly chahiye.

Normal application containers ke liye bridge network generally better default choice hai.

---

## 8. None Network

None network ka use tab hota hai jab container ko normal external network connectivity nahi deni ho.

Command:

```bash
docker run -d \
  --name isolated-container \
  --network none \
  alpine sleep infinity
```

### None Network Ka Behaviour

- Container ko normal external network connectivity nahi milti.
- Container kisi bridge network se connected nahi hota.
- Normal network interfaces jaise loopback available reh sakta hai.
- External communication generally possible nahi hota.

Diagram:

```text
       HOST MACHINE
             |
             X
             |
       CONTAINER
       Network: None
```

### Use Cases

- Network-isolated testing.
- Offline processing.
- Special security-sensitive workloads.
- Aise tasks jahan external communication nahi chahiye.

**Important:** None network ka matlab complete security isolation nahi hai. Filesystem, process aur other security controls separately configure karne hote hain.

---

## 9. Bridge vs Host vs None

| Feature | Bridge | Host | None |
|---|---|---|---|
| Network isolation | Yes | Reduced | Strong network isolation |
| Container IP | Yes | Host namespace shared | Normal external IP nahi |
| External access | Port publishing se | Host network directly | Normally unavailable |
| Container communication | Same network par | Host network ke through | Normal network communication nahi |
| Common use | Applications | Special networking needs | Isolated workloads |

---

## 10. Custom Bridge Network

Ab ek important concept samajhte hain.

Default bridge network ke comparison mein custom bridge network container-to-container communication ko manage karna easy banata hai.

### Custom Network Ki Zarurat Kyun?

Maan lo tumhare paas do containers hain:

- app-1
- app-2

Agar dono same custom bridge network par connected hain, toh Docker embedded DNS ke through container names resolve kar sakta hai.

Iska matlab tum IP address ke bajaye container name use kar sakte ho.

### Step 1: Custom Network Create Karo

```bash
docker network create my-network
```

Yahan:
- `docker network create` = New network create karta hai.
- `my-network` = Network ka name.

### Step 2: First Container Run Karo

```bash
docker run -d \
  --name app-1 \
  --network my-network \
  nginx
```

### Step 3: Second Container Run Karo

```bash
docker run -d \
  --name app-2 \
  --network my-network \
  nginx
```

Ab dono containers same custom bridge network par connected hain.

### Step 4: Container Name Se Communication

```bash
docker exec app-1 getent hosts app-2
```

Ye command Docker ke internal DNS se `app-2` ka IP resolve karne ka test karti hai.

Agar `getent` command available nahi hai, toh suitable networking utility wale test container ka use kar sakte ho.

### Architecture

```text
             my-network
        Custom Bridge Network
                 |
       ┌─────────┴─────────┐
       |                   |
       v                   v
    app-1                app-2
       |                   |
       └────── DNS ────────┘
          app-1 / app-2
```

Ab IP addresses manually remember karne ki zarurat nahi hai.

Docker network ke andar container names resolve ho sakte hain.

---

## 11. Agar Third Container Network Se Connected Nahi Hai Toh?

Maan lo tumne third container create kiya:

```bash
docker run -d \
  --name app-3 \
  nginx
```

Is command mein `--network my-network` specify nahi kiya.

Linux Docker Engine par ye container generally default bridge network se connect hoga.

Ab:

- app-1 = my-network
- app-2 = my-network
- app-3 = default bridge

app-1 aur app-2 same custom network par hain.

app-3 us network ka member nahi hai.

Isliye app-1 aur app-2 ka network-based name discovery app-3 ke liye available nahi hogi.

Agar app-3 ko bhi same network mein connect karna hai:

```bash
docker network connect my-network app-3
```

Ab app-3 bhi custom network ka member ho sakta hai.

### Network Membership Check

```bash
docker network inspect my-network
```

Is command se network ke connected containers aur unki networking details dekh sakte ho.

---

## 12. Custom Bridge Network Microservices Mein Kyun Important Hai?

Maan lo tumhari MiniShop application mein ye services hain:

- Product Service
- Order Service
- Payment Service
- PostgreSQL

In sabko ek suitable Docker network par connect kar sakte ho.

```text
             minishop-network
              Custom Bridge
                    |
       ┌────────────┼────────────┐
       |            |            |
       v            v            v
 Product Service  Order Service  Payment Service
       |            |            |
       └────────────┼────────────┘
                    |
                    v
               PostgreSQL
```

Example database connection:

```properties
spring.datasource.url=jdbc:postgresql://postgres:5432/minishop
```

Yahan `postgres` PostgreSQL container ya Compose service ka network-resolvable name hai.

Important:
- `localhost` container ke andar usi container ko refer karta hai.
- Agar Spring Boot alag container mein hai, toh `localhost:5432` se PostgreSQL container automatically access nahi hoga.
- Same custom network par database service ka naam use karna better approach hai.

**Production Insight:** Application aur database containers ko same internal network par rakh sakte ho, aur database ka port public host interface par publish karne ki zarurat nahi hoti.

---

## 13. Important Docker Networking Commands

| Command | Purpose |
|---|---|
| `docker network ls` | Available networks list karna |
| `docker network create my-network` | Custom network create karna |
| `docker network inspect my-network` | Network details dekhna |
| `docker network connect my-network app-1` | Existing container ko network se connect karna |
| `docker network disconnect my-network app-1` | Container ko network se disconnect karna |
| `docker network rm my-network` | Network remove karna |
| `docker port app-1` | Container ke published ports dekhna |
| `docker inspect app-1` | Container networking details inspect karna |

### Network Remove Karna

```bash
docker network rm my-network
```

Network remove karne se pehle uske connected containers disconnect/remove karne pad sakte hain.

---

## 14. Important Technical Clarifications

### 14.1 Container Running Hai, Toh Application Accessible Hogi?

Nahi.

Container running hone ka matlab sirf itna hai ki container ka main process running hai.

Application access ke liye:
- Application correct interface aur port par listen kare.
- Network connectivity configured ho.
- Firewall aur routing allow karein.
- Required host port publish ho, agar external access chahiye.

### 14.2 Kya Port Mapping Container-to-Container Communication Ke Liye Zaroori Hai?

Generally nahi.

Same Docker network par connected containers directly communicate kar sakte hain using container/service names and internal ports.

Port publishing mainly host ya external clients se access ke liye hoti hai.

### 14.3 `localhost` Ka Meaning Kya Hai?

`localhost` current network namespace ko refer karta hai.

Agar Spring Boot container ke andar ho:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/minishop
```

Toh ye Spring Boot container ke apne localhost par PostgreSQL search karega, doosre container par nahi.

Custom network par:

```properties
spring.datasource.url=jdbc:postgresql://postgres:5432/minishop
```

use karna chahiye, assuming database ka network name `postgres` hai.

### 14.4 Kya Custom Bridge Automatically Secure Hai?

Custom bridge network network segmentation aur isolation provide karta hai, lekin ye complete security boundary nahi hai.

Sensitive services ke liye authentication, authorization, firewall rules aur proper network segmentation bhi required hain.

### 14.5 Kya Bridge Network Containers Ko Internet Access Deta Hai?

Default Linux Docker bridge configuration mein containers generally outbound internet access kar sakte hain, agar host networking, NAT aur firewall configuration allow kare.

Lekin inbound external access ke liye port publishing ya suitable routing configuration required ho sakti hai.

---

## 15. Practical Checklist – Next Hands-on

Next practical mein hum ye steps perform karenge:

- [ ] Docker network list karna.
- [ ] Default bridge network inspect karna.
- [ ] Nginx container run karna.
- [ ] `-p 8080:80` se port mapping karna.
- [ ] Browser/curl se application access karna.
- [ ] Custom bridge network create karna.
- [ ] Do containers ko same network par run karna.
- [ ] Container name se DNS resolution test karna.
- [ ] Third container ko different network par run karna.
- [ ] Third container ko custom network se connect karna.
- [ ] Host network ka behaviour observe karna.
- [ ] None network ka behaviour observe karna.

---

## 16. Interview Questions

**Q1. What is Docker networking?**

Docker networking enables communication between containers, host machines, and external networks.

**Q2. What is the default network driver in Docker?**

For normal Linux Docker Engine installations, the default network driver is bridge.

**Q3. What is port mapping in Docker?**

Port mapping publishes a container port on a host port, allowing clients to access the containerized application through the host.

**Q4. What is the difference between bridge and host networking?**

Bridge networking provides a separate network namespace and virtual network, whereas host networking shares the host's network namespace.

**Q5. What is the purpose of the none network?**

It provides a container without normal external network connectivity.

**Q6. Why do we use custom bridge networks?**

Custom bridge networks provide better isolation and automatic container-name-based DNS discovery.

**Q7. Can two containers communicate without publishing ports?**

Yes. Containers connected to the same Docker network can communicate using their internal listening ports.

**Q8. Why should we avoid using localhost to connect two containers?**

Because localhost inside a container refers to that container's own network namespace, not another container.

**Q9. What is the difference between EXPOSE and -p?**

`EXPOSE` documents a container port in image metadata, whereas `-p` actually publishes a host port.

---

## 17. Final Mental Model

```text
              DOCKER NETWORKING
                     |
       ┌─────────────┼──────────────┐
       |             |              |
       v             v              v
     BRIDGE         HOST           NONE
       |             |              |
       v             v              v
   Separate       Shares Host     No Normal
   Network        Network         Connectivity
   Namespace      Namespace
       |
       v
  CUSTOM BRIDGE
       |
       v
  Container Name
  DNS Discovery
       |
       v
  Container-to-Container
  Communication


       PORT MAPPING
            |
            v
   Host Port : Container Port
            |
            v
     External Access
```

### Quick Revision

- Docker Networking = Communication mechanism.
- Bridge = Separate container network.
- Host = Host network namespace sharing.
- None = No normal external network connectivity.
- Custom Bridge = Container-name-based DNS discovery.
- `-p` = Host port publish karna.
- `EXPOSE` = Port metadata/documentation.
- `localhost` = Current network namespace.

**One-line takeaway:** Docker networking containers ko securely aur efficiently host, internet aur other containers ke saath communicate karne ki facility provide karta hai.
