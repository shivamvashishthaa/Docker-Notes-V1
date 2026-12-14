# Docker CMD vs ENTRYPOINT – Complete Guide

## 1. Introduction

Dockerfile mein `CMD` aur `ENTRYPOINT` dono instructions container start hone par execute hone wale command ko define karte hain.

Dono ka syntax similar ho sakta hai, lekin runtime par arguments pass karne ka behavior different hota hai.

**Main difference:**

- `CMD` – Default command ya default arguments define karta hai. Runtime par ise override kiya ja sakta hai.
- `ENTRYPOINT` – Container ka primary executable define karta hai. Runtime arguments normally is executable ke saath append hote hain.

## 2. CMD Instruction

`CMD` Docker container ke liye default command ya default arguments define karta hai.

Agar `docker run` ke time koi additional command provide nahi ki jaati, toh Dockerfile ka default `CMD` execute hota hai.

### Syntax

```dockerfile
CMD ["executable", "parameter1", "parameter2"]
```

Ye exec form hai aur generally recommended hai.

### Practical 1: CMD ka basic example

**Step 1: Dockerfile create karo**

```dockerfile
FROM ubuntu

CMD ["echo", "Hello from CMD"]
```

Explanation:

- `FROM ubuntu` – Ubuntu base image use hogi.
- `CMD` – Container start hone par `echo` execute karega.
- `Hello from CMD` – Default message hai.

**Step 2: Image build karo**

```bash
docker build -t cmd-demo .
```

Explanation:

- `docker build` – Dockerfile se image banata hai.
- `-t cmd-demo` – Image ko naam deta hai.
- `.` – Current directory ko build context banata hai.

**Step 3: Container run karo**

```bash
docker run cmd-demo
```

Output:

```text
Hello from CMD
```

Docker ne Dockerfile mein defined default command execute kar diya.

### Practical 2: CMD ko runtime par override karna

Ab same image ko different argument ke saath run karte hain:

```bash
docker run cmd-demo echo "Hi from runtime"
```

Output:

```text
Hi from runtime
```

Kya hua?

Docker ne Dockerfile ke default CMD ko replace kar diya.

Pehle:

```dockerfile
CMD ["echo", "Hello from CMD"]
```

Runtime par:

```bash
docker run cmd-demo echo "Hi from runtime"
```

Final command:

```bash
echo "Hi from runtime"
```

**Important:** CMD override hone par purana default command execute nahi hota.

## 3. ENTRYPOINT Instruction

`ENTRYPOINT` container ka primary executable define karta hai.

Iska purpose aisa command define karna hai jise container ke primary behavior ke roop mein execute kiya jaana chahiye.

Runtime par diye gaye additional arguments normally ENTRYPOINT ke saath append hote hain.

### Syntax

```dockerfile
ENTRYPOINT ["executable", "parameter1"]
```

### Practical 1: ENTRYPOINT ka basic example

**Step 1: Custom Dockerfile create karo**

File name:

```text
new-docker-file
```

Content:

```dockerfile
FROM ubuntu

ENTRYPOINT ["echo", "Hello from ENTRYPOINT"]
```

**Step 2: Custom Dockerfile se image build karo**

```bash
docker build -t entrypoint-demo -f new-docker-file .
```

Explanation:

- `-t entrypoint-demo` – Image ka naam.
- `-f new-docker-file` – Custom Dockerfile specify karta hai.
- `.` – Current directory build context hai.

Normally Docker default naam `Dockerfile` ko search karta hai. `-f` se hum custom filename specify kar sakte hain.

**Step 3: Container run karo**

```bash
docker run entrypoint-demo
```

Output:

```text
Hello from ENTRYPOINT
```

### Practical 2: ENTRYPOINT ke saath runtime arguments

Ab runtime par additional argument pass karte hain:

```bash
docker run entrypoint-demo "Hi from runtime"
```

Output:

```text
Hello from ENTRYPOINT Hi from runtime
```

Kya hua?

Docker ne runtime argument ko ENTRYPOINT ke saath append kar diya.

Conceptually final command:

```bash
echo "Hello from ENTRYPOINT" "Hi from runtime"
```

**Important:** ENTRYPOINT ka original executable replace nahi hua. Additional argument uske saath append hua.

## 4. CMD vs ENTRYPOINT – Direct Comparison

| Feature | CMD | ENTRYPOINT |
|---|---|---|
| Purpose | Default command/arguments | Primary executable |
| Runtime arguments | Default CMD replace karte hain | ENTRYPOINT ke saath append hote hain |
| Override | Easily overridden | Usually executable fixed rehta hai |
| Best use | Default behavior | Container ka main application |
| Together | Default arguments provide kar sakta hai | Main executable define karta hai |

### Visual understanding

**CMD:**

```text
Dockerfile CMD
      |
      v
docker run image
      |
      v
Default CMD executes

docker run image new-command
      |
      v
Default CMD replaced
```

**ENTRYPOINT:**

```text
Dockerfile ENTRYPOINT
      |
      v
docker run image
      |
      v
ENTRYPOINT executes

docker run image extra-argument
      |
      v
ENTRYPOINT + extra-argument
```

## 5. CMD and ENTRYPOINT Together

Ye sabse important practical aur interview concept hai.

Jab hum ek Dockerfile mein `ENTRYPOINT` aur `CMD` dono define karte hain:

- `ENTRYPOINT` primary executable define karta hai.
- `CMD` default arguments provide karta hai.
- Runtime par provided arguments default CMD arguments ko replace kar dete hain.
- ENTRYPOINT normally unchanged rehta hai.

### Practical Example

**Step 1: Dockerfile create karo**

File name:

```text
combo
```

Content:

```dockerfile
FROM ubuntu

ENTRYPOINT ["echo"]

CMD ["Hello from combo file"]
```

Yahan:

- ENTRYPOINT = `echo`
- CMD = `Hello from combo file`

**Step 2: Image build karo**

```bash
docker build -t combo-demo -f combo .
```

**Step 3: Container run karo**

```bash
docker run combo-demo
```

Output:

```text
Hello from combo file
```

Conceptually final command:

```bash
echo "Hello from combo file"
```

### Runtime par CMD arguments override karna

Ab execute karo:

```bash
docker run combo-demo "Hi from runtime"
```

Output:

```text
Hi from runtime
```

Conceptually final command:

```bash
echo "Hi from runtime"
```

Kya change hua?

- `ENTRYPOINT ["echo"]` same raha.
- Dockerfile ka default CMD replace ho gaya.
- Runtime argument ne CMD ki jagah le li.

### Combined behavior ka summary

| Dockerfile | Runtime command | Result |
|---|---|---|
| ENTRYPOINT echo + CMD Hello | `docker run combo-demo` | Hello |
| ENTRYPOINT echo + CMD Hello | `docker run combo-demo Hi` | Hi |
| ENTRYPOINT echo + CMD Hello | `docker run combo-demo Welcome` | Welcome |

## 6. Important Technical Clarifications

### 6.1 Exec Form vs Shell Form

Dockerfile mein CMD aur ENTRYPOINT likhne ke do common forms hote hain.

**Exec Form – Recommended**

```dockerfile
CMD ["echo", "Hello"]
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Is form mein command directly execute hota hai. Shell automatically insert nahi hoti.

**Shell Form**

```dockerfile
CMD echo Hello
ENTRYPOINT java -jar app.jar
```

Shell form generally shell ke through execute hota hai. Linux par typically `/bin/sh -c` use hota hai.

Production applications ke liye exec form prefer karo, kyunki process signals aur graceful shutdown handling better hoti hai.

### 6.2 ENTRYPOINT ka override bhi possible hai

ENTRYPOINT ko permanently unchangeable samajhna galat hai.

Runtime par `--entrypoint` flag se ise override kar sakte hain:

```bash
docker run --entrypoint /bin/bash ubuntu
```

Yahan default ENTRYPOINT ko `/bin/bash` se replace kiya gaya hai.

### 6.3 Multiple CMD Instructions

Dockerfile mein multiple CMD instructions likhne ka generally koi benefit nahi hota.

Last CMD instruction effective hoti hai.

Example:

```dockerfile
FROM ubuntu

CMD ["echo", "First"]

CMD ["echo", "Second"]
```

Effective CMD:

```dockerfile
CMD ["echo", "Second"]
```

### 6.4 Multiple ENTRYPOINT Instructions

Multiple ENTRYPOINT instructions bhi avoid karo. Dockerfile mein last ENTRYPOINT effective hoti hai.

Ek clear primary ENTRYPOINT maintain karna better practice hai.

### 6.5 ENTRYPOINT + CMD ka exec form behavior

Agar dono exec form mein hain:

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--server.port=8080"]
```

Default final command:

```bash
java -jar app.jar --server.port=8080
```

Runtime:

```bash
docker run my-java-app --server.port=9090
```

Final command:

```bash
java -jar app.jar --server.port=9090
```

Default CMD arguments replace ho gaye.

## 7. Real-World Application

Suppose hum Java Spring Boot application Dockerize kar rahe hain.

Dockerfile:

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/shop-app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]

CMD ["--server.port=8080"]
```

Build:

```bash
docker build -t shop-app:v1 .
```

Default run:

```bash
docker run -p 8080:8080 shop-app:v1
```

Application port 8080 par start hogi.

Custom port:

```bash
docker run -p 9090:9090 shop-app:v1 --server.port=9090
```

Ab application port 9090 par start hogi.

Is example mein:

- ENTRYPOINT Java application ko execute karta hai.
- CMD default Spring Boot arguments provide karta hai.
- Runtime arguments se default port change kiya ja sakta hai.

**Architect perspective:** Java application ke liye ENTRYPOINT + CMD ka combination useful hai, kyunki application executable stable rehta hai aur runtime configuration flexible rehti hai.

## 8. Common Mistakes

1. CMD ko permanent command samajhna – runtime par override ho sakta hai.
2. ENTRYPOINT ko impossible-to-override samajhna – `--entrypoint` se override ho sakta hai.
3. CMD + ENTRYPOINT mein CMD ko separate process samajhna – CMD default arguments provide karta hai.
4. Exec form aur shell form ko identical samajhna – signal handling aur shell behavior different hota hai.
5. Har Dockerfile mein dono instructions use karna – zaroori nahi hai. Application requirement ke according choose karo.

## 9. Interview Questions and Answers

**Q1. What is the difference between CMD and ENTRYPOINT?**

CMD provides default command or arguments that can be overridden at runtime. ENTRYPOINT defines the primary executable, and runtime arguments are normally appended to it.

**Q2. Can we use CMD and ENTRYPOINT together?**

Yes. ENTRYPOINT defines the executable, while CMD provides default arguments to that executable.

**Q3. What happens when runtime arguments are passed to a container using CMD only?**

The default CMD instruction is replaced by the runtime command and its arguments.

**Q4. What happens when runtime arguments are passed to a container using ENTRYPOINT only?**

The runtime arguments are appended to the ENTRYPOINT command.

**Q5. Which form is recommended: Exec Form or Shell Form?**

Exec form is generally recommended because it executes the application directly and provides more predictable signal handling.

**Q6. Can we override ENTRYPOINT at runtime?**

Yes, by using the `--entrypoint` option with `docker run`.

**Q7. What happens if multiple CMD instructions are present?**

The last CMD instruction takes effect.

**Q8. Why do we use ENTRYPOINT in Java applications?**

It defines the Java application as the container's primary executable, while CMD can provide default application arguments.

## 10. Practical Checklist

- [ ] CMD-only Dockerfile create kiya.
- [ ] CMD default output verify kiya.
- [ ] Runtime par CMD override kiya.
- [ ] ENTRYPOINT-only Dockerfile create kiya.
- [ ] ENTRYPOINT ke saath runtime arguments pass kiye.
- [ ] Custom Dockerfile ko `-f` se build kiya.
- [ ] CMD + ENTRYPOINT combination test kiya.
- [ ] Runtime par default CMD arguments replace kiye.
- [ ] Exec form aur shell form ka difference samjha.
- [ ] Java application ka real-world example samjha.

## 11. Quick Revision Cheat Sheet

| Requirement | Instruction |
|---|---|
| Default command | CMD |
| Default arguments | CMD |
| Fixed primary executable | ENTRYPOINT |
| Runtime arguments append karne hain | ENTRYPOINT |
| ENTRYPOINT ke default arguments dene hain | CMD + ENTRYPOINT |
| Runtime par ENTRYPOINT change karna | `--entrypoint` |

### Final Mental Model

**CMD = Default behavior**

**ENTRYPOINT = Main executable**

**ENTRYPOINT + CMD = Fixed executable + default arguments**

Example:

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--server.port=8080"]
```

Iska simple meaning:

Java application fixed hai, lekin default startup arguments runtime par change kiye ja sakte hain.

---

## 12. Mentor Checkpoint

Abhi humne CMD aur ENTRYPOINT ka concept complete kiya hai. Agla step tabhi lenge jab ye behavior practically clear ho.

**Question:**

Suppose Dockerfile mein ye likha hai:

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--server.port=8080"]
```

Aur hum run karte hain:

```bash
docker run my-app --server.port=9090
```

Final command kya execute hogi?

Iska answer khud reason karke dena. Sirf command nahi, ye bhi explain karna ki CMD replace kyun hua aur ENTRYPOINT kyun nahi.
