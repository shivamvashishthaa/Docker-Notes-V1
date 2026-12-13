# Docker Installation on Linux, macOS & Windows

## 1. Installation Overview

Docker installation ka process operating system ke according different hota hai.

| Operating System | Installation Method | Docker Runtime |
|---|---|---|
| Ubuntu Linux | Docker Engine packages | Docker Engine |
| macOS | Docker Desktop | Docker Engine inside Linux VM |
| Windows | Docker Desktop | Docker Engine, generally through WSL 2 |

**Important:**
- Linux par directly Docker Engine install kar sakte hain.
- macOS aur Windows par generally Docker Desktop use hota hai.
- Docker CLI aur Docker Engine alag components hain.
- CLI commands execute karne ke liye Docker Engine accessible aur running hona chahiye.

---

## 2. Linux Installation Using Ubuntu EC2

Practical installation ke liye Ubuntu-based Amazon EC2 instance use kiya ja sakta hai.

### 2.1 Launch an EC2 Instance

AWS Console mein:

1. EC2 service open karo.
2. Launch Instance select karo.
3. Instance name: `docker-lab`
4. Operating System: Ubuntu.
5. Instance type: suitable lab instance, jaise `t3.micro`.
6. Key pair select ya create karo.
7. Required network configuration select karo.
8. Launch Instance.

**Why EC2?**

- Isolated Linux environment milta hai.
- Docker installation aur practice kar sakte hain.
- Practice complete hone par instance stop kar sakte hain.
- Baad mein same instance restart karke continue kar sakte hain.

**Cost warning:** Instance stop karne se compute charges rukte hain, lekin EBS storage aur kuch associated resources ke charges continue ho sakte hain.

### 2.2 Connect to EC2 Using SSH

EC2 dashboard se instance select karke Connect → SSH Client open karo.

Example:

```bash
ssh -i "ubuntu-local.pem" ubuntu@<EC2_PUBLIC_IP>
```

Command explanation:

- `ssh`: Secure Shell connection establish karta hai.
- `-i`: Private key file specify karta hai.
- `ubuntu-local.pem`: EC2 private key.
- `ubuntu`: Ubuntu AMI ka default user.
- `<EC2_PUBLIC_IP>`: Instance ka public IP address.

Private key permissions issue aaye toh:

```bash
chmod 400 ubuntu-local.pem
```

`chmod 400` private key ko owner ke liye read-only banata hai.

**Machine:** Ye commands Gray/control laptop ke terminal par execute hongi, jabki Docker installation commands SSH connect hone ke baad EC2/Black machine par execute hongi.

---

## 3. Remove Conflicting Packages

Docker install karne se pehle kuch conflicting packages remove karne pad sakte hain.

Official Docker Ubuntu installation documentation ke according:

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y $pkg
done
```

### Why remove these packages?

System mein pehle se installed alternative ya older container packages Docker ke official packages ke saath conflict kar sakte hain.

**Important:** Package removal command ko blindly execute nahi karna chahiye. Existing system par pehle check karo ki packages installed hain ya nahi aur unka use kisi existing application mein toh nahi ho raha.

---

## 4. Configure Docker's Official APT Repository

Ubuntu mein APT package manager use hota hai.

Docker ke official packages install karne ke liye pehle GPG key aur repository configure karte hain.

### 4.1 Update Package Index and Install Prerequisites

```bash
sudo apt-get update

sudo apt-get install -y ca-certificates curl
```

- `apt-get update`: Available repositories se package metadata refresh karta hai.
- `ca-certificates`: HTTPS certificate verification ke liye.
- `curl`: URL se data download karne ke liye.
- `-y`: Installation confirmation automatically accept karta hai.

### 4.2 Create Keyring Directory

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

- `install`: File/directory create aur permissions set kar sakta hai.
- `-m 0755`: Directory permissions set karta hai.
- `/etc/apt/keyrings`: Repository signing keys ka location.

### 4.3 Download Docker GPG Key

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

GPG key ka purpose repository packages ki authenticity verify karna hai.

Options:
- `-f`: HTTP errors par fail.
- `-s`: Silent mode.
- `-S`: Error hone par error message show.
- `-L`: Redirects follow.
- `-o`: Output file specify.

### 4.4 Add Docker APT Repository

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null
```

Important components:

- `dpkg --print-architecture`: System architecture detect karta hai.
- `/etc/os-release`: Ubuntu release information provide karta hai.
- `UBUNTU_CODENAME`: Ubuntu release codename.
- `signed-by`: APT ko batata hai ki repository ke packages kis key se verify karne hain.
- `tee`: Repository configuration file create karta hai.
- `stable`: Docker ka stable package channel.

Ab package index refresh karo:

```bash
sudo apt-get update
```

---

## 5. Install Docker Engine and Plugins

Official repository configure hone ke baad Docker packages install karo.

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Package Explanation

| Package | Purpose |
|---|---|
| `docker-ce` | Docker Engine |
| `docker-ce-cli` | Docker command-line interface |
| `containerd.io` | Container lifecycle management runtime |
| `docker-buildx-plugin` | Advanced image building |
| `docker-compose-plugin` | Docker Compose v2 |

**Important distinction:**

Docker install karne ka matlab sirf ek package install karna nahi hai. Docker ecosystem mein multiple components milkar kaam karte hain.

---

## 6. Start and Enable Docker Service

Docker installation ke baad service start aur enable karo.

```bash
sudo systemctl start docker
```

Docker service immediately start hoti hai.

```bash
sudo systemctl enable docker
```

System boot hone par Docker automatically start hogi.

Dono operations ek command mein:

```bash
sudo systemctl enable --now docker
```

Status verify:

```bash
sudo systemctl status docker
```

Expected status:

```text
Active: active (running)
```

Docker version check:

```bash
docker --version
```

Detailed client/server information:

```bash
docker version
```

**Difference:**
- `docker --version`: CLI version show karta hai.
- `docker version`: Client aur server/Engine ki version information show karta hai.

---

## 7. Run Docker Without sudo

By default, Linux par Docker commands execute karne ke liye `sudo` ki requirement ho sakti hai.

Example:

```bash
sudo docker run hello-world
```

Lekin daily development mein baar-baar `sudo` likhna inconvenient hota hai.

Iske liye user ko Docker group mein add kar sakte hain.

### 7.1 Add User to Docker Group

```bash
sudo usermod -aG docker $USER
```

Command explanation:

- `usermod`: Existing Linux user ki properties modify karta hai.
- `-a`: Existing supplementary groups preserve karke new group add karta hai.
- `-G`: Supplementary groups specify karta hai.
- `docker`: Target group.
- `$USER`: Current logged-in username.

### 7.2 Why Does Permission Denied Occur?

User ko Docker group mein add karne ke baad current login session mein group membership immediately update nahi hoti.

Isliye command:

```bash
docker run hello-world
```

Permission denied de sakti hai.

**Important correction:** Linux ko reboot karna mandatory nahi hai. Naya login session establish karna sufficient hai.

Options:

```bash
newgrp docker
```

Ya SSH session se logout karke dobara login karo.

Group verify:

```bash
groups
```

Output mein `docker` group present hona chahiye.

### Security Warning

Docker group membership effectively root-level privileges provide kar sakti hai.

Docker group ka member host par privileged actions perform kar sakta hai. Isliye production systems mein sirf trusted users ko Docker group membership deni chahiye.

---

## 8. Run Your First Docker Container

Ab Docker installation verify karte hain.

```bash
docker run hello-world
```

Expected workflow:

1. Docker CLI command receive karta hai.
2. Docker Engine check karta hai ki `hello-world` image locally available hai ya nahi.
3. Image missing hone par configured registry se pull karta hai.
4. Image se container create hota hai.
5. Container execute hota hai.
6. Hello-world message terminal par display hota hai.
7. Container process complete hone ke baad exit ho jata hai.

Example output:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### Verify Containers

```bash
docker ps
```

Running containers show karega.

```bash
docker ps -a
```

Running aur stopped/exited containers dono show karega.

`hello-world` container normally execute hone ke baad exited state mein dikhega. Ye expected behaviour hai.

---

## 9. Docker Installation on macOS

macOS par Docker Desktop use karna easiest approach hai.

### Installation Steps

1. Official Docker website open karo.
2. Docker Desktop for Mac download karo.
3. Apne processor ke according package select karo:
   - Apple Silicon
   - Intel Chip
4. Downloaded `.dmg` file open karo.
5. Docker Desktop ko Applications folder mein install karo.
6. Docker Desktop launch karo.
7. Required permissions accept karo.
8. Docker Engine ready hone ka wait karo.

### Verify Installation

Terminal open karke:

```bash
docker --version
```

Then:

```bash
docker run hello-world
```

Docker Desktop background mein Docker Engine provide karta hai.

**Important architecture detail:**

macOS Linux kernel use nahi karta. Containers Linux kernel features par depend karte hain. Isliye Docker Desktop ek lightweight Linux virtual machine ke andar Docker Engine run karta hai.

---

## 10. Docker Installation on Windows

Windows par Docker Desktop use kiya ja sakta hai.

### Installation Steps

1. Official Docker website open karo.
2. Docker Desktop for Windows download karo.
3. System requirements verify karo.
4. WSL 2 backend setup/enable karo, agar required ho.
5. Docker Desktop installer execute karo.
6. Installation complete hone ke baad Docker Desktop launch karo.
7. Engine ready hone ka wait karo.

### Verify Installation

PowerShell ya terminal open karo:

```powershell
docker --version
```

Then:

```powershell
docker run hello-world
```

### What is WSL 2?

WSL ka full form hai Windows Subsystem for Linux.

WSL 2 Windows ke andar Linux environment provide karta hai. Docker Desktop is Linux environment ka use karke Linux containers run kar sakta hai.

---

## 11. Docker Engine vs Docker Desktop

| Feature | Docker Engine | Docker Desktop |
|---|---|---|
| Primary use | Linux servers | Developer desktops |
| Installation | Linux packages | Desktop application |
| GUI | Not required | Available |
| Background engine | Linux service | Desktop-managed environment |
| Common environment | EC2, Ubuntu server | macOS, Windows |

Docker Desktop sirf GUI nahi hai. Ye Docker Engine aur additional development tools manage karta hai.

---

## 12. Important Troubleshooting

### Issue 1: Permission Denied

```text
permission denied while trying to connect to the Docker daemon socket
```

Possible solution:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

Ya logout/login.

### Issue 2: Docker Service Not Running

Check:

```bash
sudo systemctl status docker
```

Start:

```bash
sudo systemctl start docker
```

### Issue 3: Docker Command Not Found

```text
docker: command not found
```

Check Docker CLI installation:

```bash
which docker
```

Ubuntu par required packages install/verify karo.

### Issue 4: Cannot Pull Image

Possible causes:
- Internet connectivity issue.
- DNS issue.
- Registry unavailable.
- Proxy/firewall restriction.
- Docker daemon configuration issue.

Useful command:

```bash
docker pull hello-world
```

### Issue 5: Docker Desktop Engine Not Running

- Docker Desktop launch karo.
- Engine startup complete hone do.
- Windows par WSL 2 status verify karo.
- Terminal mein `docker version` execute karo.

---

## 13. Useful Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `docker --version` | Docker CLI version |
| `docker version` | Client and Engine version |
| `docker info` | Docker Engine details |
| `docker run hello-world` | First container run |
| `docker ps` | Running containers |
| `docker ps -a` | All containers |
| `docker images` | Local images |
| `docker pull nginx` | Image download |
| `sudo systemctl start docker` | Start Docker |
| `sudo systemctl enable docker` | Enable at boot |
| `sudo systemctl status docker` | Service status |
| `groups` | Current user groups |

---

## 14. Practical Installation Checklist

- [ ] Ubuntu EC2 instance launched.
- [ ] SSH connection established.
- [ ] Conflicting packages checked.
- [ ] Docker GPG key configured.
- [ ] Docker APT repository added.
- [ ] Docker Engine installed.
- [ ] Docker service started and enabled.
- [ ] Docker CLI version verified.
- [ ] User added to Docker group, if required.
- [ ] New login session established.
- [ ] `docker run hello-world` successfully executed.
- [ ] Docker Desktop installation understood for macOS and Windows.

---

## 15. Important Technical Clarifications

1. **Docker did not require a Linux reboot after group modification.** A new login session or `newgrp docker` is sufficient.
2. **Docker group is privileged.** It should not be treated as an ordinary non-root group.
3. **Docker Desktop and Docker Engine are not identical.** Desktop manages the Engine and additional developer features.
4. **Docker image pull requires registry connectivity only when the image is not already available locally.**
5. **Latest package does not mean a fixed version.** Production environments should generally use tested and controlled package versions rather than blindly following latest.
6. **EC2 stop is not the same as termination.** Stop preserves the instance and its attached EBS storage; termination can delete resources depending on configuration.

---

## 16. Final Mental Model

```text
Ubuntu Linux
    |
    v
Install Docker Engine
    |
    v
Start Docker Service
    |
    v
Configure User Permissions
    |
    v
Docker CLI
    |
    v
Docker Engine
    |
    v
Pull hello-world Image
    |
    v
Create and Run Container
    |
    v
Installation Verified
```

macOS aur Windows par Docker Desktop installation aur engine lifecycle ko manage karta hai, jabki Linux server par Docker Engine directly install kiya ja sakta hai.

**Next Topic: Docker Installation Verification and First Hands-on Commands**

Installation ke baad images, containers aur Docker Engine ke saath practical work start karenge.
