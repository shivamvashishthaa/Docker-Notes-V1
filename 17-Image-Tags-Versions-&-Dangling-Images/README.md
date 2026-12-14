# Docker Image Tags & Dangling Images

## 1. Introduction

Jab hum Docker container run karte hain:

```bash
docker run -d nginx
```

Docker internally check karta hai ki `nginx` image locally available hai ya nahi.

Agar image local system mein available nahi hai, toh Docker configured registry (normally Docker Hub) se image pull karta hai.

Output mein tumhe kuch aisa message mil sakta hai:

```text
Unable to find image 'nginx:latest' locally
```

Yahan ek important question hai:

Humne command mein `latest` specify nahi kiya, phir Docker ne `nginx:latest` kyun search kiya?

Aur Docker images list mein kabhi-kabhi aise entries kyun dikhai deti hain?

```text
<none>    <none>
```

In concepts ko samajhne ke liye humein do topics samajhne honge:

1. Docker Image Tags
2. Dangling Images

---

## 2. What is a Docker Image Tag?

Docker image tag ek label/reference hota hai jo image ke particular variant ya release ko identify karne mein help karta hai.

Example:

```text
nginx:latest
nginx:1.27
nginx:1.28
nginx:alpine
nginx:stable
```

Yahan:

- `nginx` = Image repository/name
- `latest`, `1.27`, `1.28`, `alpine`, `stable` = Tags

### Real-World Example

Suppose tum kisi shop mein jaate ho aur salesperson se kehte ho:

"Mujhe iPhone chahiye."

Salesperson poochega:

- iPhone 13?
- iPhone 14?
- iPhone 15?

Sirf iPhone bolne se exact model clear nahi hota.

Same concept Docker images mein apply hota hai.

```text
nginx:1.27
nginx:1.28
nginx:alpine
```

Tag se humein pata chalta hai ki hum repository ka kaunsa variant select kar rahe hain.

### Tag ki Syntax

```bash
docker pull <image-name>:<tag>
```

Examples:

```bash
docker pull nginx:1.27
docker pull nginx:alpine
docker pull ubuntu:24.04
docker pull python:3.14
```

Note: Ye examples tags ke format ko samjhane ke liye hain. Actual tag availability Docker Hub par verify karni chahiye.

---

## 3. What is the `latest` Tag?

Jab tum image ka tag specify nahi karte:

```bash
docker pull nginx
```

Docker ise default tag `latest` ke saath interpret karta hai:

```bash
docker pull nginx:latest
```

Dono commands ka meaning same hai.

### Important: `latest` Does Not Mean Newest Automatically

Ye Docker ka bahut important concept hai.

`latest` ka meaning automatically ye nahi hota ki Docker Hub par available sabse recent software release wahi hai.

`latest` ek normal tag hai jise image publisher maintain karta hai.

Example:

```text
nginx:latest
```

Publisher is tag ko kisi image release ke saath associate karta hai.

Agar publisher future mein is tag ko update nahi karta, toh ye purane image ko hi refer kar sakta hai.

Isliye:

**latest tag ≠ Guaranteed latest software version**

### Example

Suppose publisher ne tags publish kiye:

```text
nginx:1.27
nginx:1.28
nginx:latest
```

Ho sakta hai `latest` currently `1.28` ko point kar raha ho.

Future mein publisher naya release publish kare aur `latest` update kar de, toh same command:

```bash
docker pull nginx:latest
```

different image content download kar sakti hai.

---

## 4. Why Should We Avoid `latest` in Production?

Suppose tumne production environment mein application deploy ki:

```bash
docker run -d nginx:latest
```

Kuch time baad tum wahi deployment dobara execute karte ho.

Agar publisher ne `latest` tag update kar diya hai, toh new deployment mein different image version aa sakta hai.

Isse unexpected behaviour ho sakta hai.

### Problems

1. Unexpected version changes.
2. Reproducible deployment mein difficulty.
3. Debugging complicated ho sakti hai.
4. Rollback manage karna difficult ho sakta hai.
5. Different environments mein inconsistent versions run ho sakte hain.

### Recommended Approach

Production mein explicit version tags use karo.

Avoid:

```bash
docker run -d nginx:latest
```

Prefer:

```bash
docker run -d nginx:1.28
```

Application image ka example:

```bash
docker run -d \
  --name product-api \
  product-api:2.1.0
```

### Production Best Practice

Sirf version tag use karna bhi complete guarantee nahi hai.

Agar image publisher kisi existing tag ko overwrite kar de, toh same tag different image content ko refer kar sakta hai.

Isliye highly controlled production deployments mein image digest use karna aur bhi reliable hai.

Example:

```bash
docker pull nginx@sha256:<image-digest>
```

Digest exact image content ko identify karta hai.

**Remember:**

- Tag = Human-readable image reference.
- Digest = Exact image content ka cryptographic identifier.

---

## 5. How to List Docker Images?

Locally available images dekhne ke liye:

```bash
docker images
```

Alternative:

```bash
docker image ls
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID       SIZE
nginx        latest    abc123         190MB
nginx        1.28      def456         190MB
ubuntu       24.04     ghi789         78MB
```

Important columns:

| Column | Meaning |
|---|---|
| REPOSITORY | Image name |
| TAG | Image tag |
| IMAGE ID | Local image identifier |
| CREATED | Image creation time |
| SIZE | Image size |

Ek repository ke multiple tags ho sakte hain.

Aur multiple tags same image ID ko refer bhi kar sakte hain.

---

## 6. How to Create a New Tag?

Docker mein existing image ko ek additional tag dene ke liye command hai:

```bash
docker tag <source-image> <target-image>
```

### Example

Suppose local machine par ye image available hai:

```text
nginx:latest
```

Ab hum ise additional tag dena chahte hain:

```text
nginx:v2
```

Command:

```bash
docker tag nginx:latest nginx:v2
```

Ab images list karo:

```bash
docker images
```

Possible output:

```text
REPOSITORY   TAG       IMAGE ID
nginx        latest    abc123
nginx        v2        abc123
```

Notice karo:

Dono tags ka IMAGE ID same hai.

### Important Concept

`docker tag` image ko rebuild nahi karta aur na hi image ki application version change karta hai.

Ye existing image ko ek additional reference assign karta hai.

Agar tumne:

```bash
docker tag nginx:latest nginx:v2
```

execute kiya, toh iska matlab ye nahi ki Nginx automatically version 2 ban gaya.

Tumne sirf same image ko `v2` naam ka additional tag diya hai.

**Real production versioning mein tag tabhi meaningful hai jab woh actual tested image release ko represent kare.**

---

## 7. What Are Dangling Images?

Docker image list mein kabhi-kabhi ye entries dikhai deti hain:

```text
REPOSITORY   TAG       IMAGE ID
<none>       <none>    abc123
```

Aise image entries ko dangling images kaha jaata hai, jab woh untagged hon aur kisi aur image ke through referenced na hon.

### Why Do Dangling Images Occur?

Ye situation commonly tab aati hai jab hum Docker image rebuild karte hain.

Suppose initially tumhare paas:

```text
product-api:latest
```

Image ID:

```text
abc123
```

Ab tumne same tag ke saath updated image build ki:

```bash
docker build -t product-api:latest .
```

New image ID:

```text
xyz789
```

Ab `product-api:latest` new image ko point karega.

Old image ID `abc123` ke paas koi tag nahi reh sakta.

Agar woh kisi aur image ke through referenced nahi hai, toh woh dangling image ban sakta hai.

### Visual Explanation

Before rebuild:

```text
product-api:latest
        |
        v
      abc123
```

After rebuild:

```text
product-api:latest
        |
        v
      xyz789


      abc123
      <none>:<none>
```

Old image ab untagged hai.

### Important Technical Clarification

Har `<none>:<none>` image necessarily dangling image nahi hoti.

Docker mein intermediate image layers aur untagged images bhi ho sakti hain jo kisi doosre image ke through referenced hoti hain.

Dangling image filter specifically untagged aur unreferenced images ko identify karta hai.

---

## 8. How to List Dangling Images?

Command:

```bash
docker images -f dangling=true
```

Alternative:

```bash
docker image ls --filter dangling=true
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID
<none>       <none>    abc123
<none>       <none>    def456
```

Yahan:

- `-f` = Filter option.
- `dangling=true` = Sirf dangling images show karo.

Agar koi dangling image available nahi hai, toh output empty ho sakta hai.

---

## 9. How to Remove Dangling Images?

Docker dangling images remove karne ke liye dedicated command provide karta hai:

```bash
docker image prune
```

Execution par Docker confirmation maang sakta hai.

Example:

```text
WARNING! This will remove all dangling images.
Are you sure you want to continue? [y/N]
```

Confirm karne par dangling images remove ho jaati hain.

### Without Confirmation

```bash
docker image prune -f
```

Yahan:

- `image prune` = Dangling images cleanup.
- `-f` = Force; confirmation prompt skip karta hai.

**Production warning:** Cleanup command execute karne se pehle verify karo ki kaunse resources remove honge. Production systems mein blindly cleanup commands execute mat karo.

### Verify After Cleanup

```bash
docker images -f dangling=true
```

Agar koi dangling image nahi bachi, toh output empty hoga.

---

## 10. Dangling Images vs Unused Images

Dono terms ko confuse nahi karna hai.

### Dangling Images

Untagged images jo kisi other image ke through referenced nahi hoti.

Command:

```bash
docker image prune
```

### Unused Images

Aisi images jo currently kisi container ke through use nahi ho rahi hain. Inmein tagged images bhi ho sakti hain.

Command:

```bash
docker image prune -a
```

Difference:

| Command | What it removes |
|---|---|
| `docker image prune` | Dangling images |
| `docker image prune -a` | All unused images, including tagged images |

`-a` use karne se cached images bhi remove ho sakti hain jinhe future container creation ke liye dobara pull/build karna pade.

**Important:** Image currently kisi container mein use nahi ho rahi, iska matlab ye nahi ki woh useless hai. Production rollback ke liye old tagged images intentionally preserve ki ja sakti hain.

---

## 11. Important Docker Commands – Quick Reference

| Command | Purpose |
|---|---|
| `docker pull nginx` | Default `latest` tag pull karta hai |
| `docker pull nginx:1.28` | Specific tag pull karta hai |
| `docker images` | Local images list karta hai |
| `docker image ls` | Images list karne ka alternative |
| `docker tag nginx:latest nginx:v2` | Additional tag assign karta hai |
| `docker images -f dangling=true` | Dangling images list karta hai |
| `docker image prune` | Dangling images remove karta hai |
| `docker image prune -a` | All unused images remove karta hai |
| `docker image inspect nginx` | Image metadata inspect karta hai |
| `docker image rm nginx:v2` | Specific image reference remove karta hai |

---

## 12. Production Best Practices

### 12.1 Avoid Using `latest`

Production deployments mein explicit version tags use karo.

```bash
docker run -d product-api:2.1.0
```

### 12.2 Use Immutable Image References

Critical production deployments ke liye digest pinning consider karo.

```bash
docker run -d \
  product-api@sha256:<image-digest>
```

### 12.3 Maintain Version History

Example:

```text
product-api:1.0.0
product-api:1.1.0
product-api:1.2.0
product-api:2.0.0
```

Isse rollback aur debugging easier hoti hai.

### 12.4 Clean Up Dangling Images

Regularly Docker disk usage monitor karo:

```bash
docker system df
```

Dangling images inspect karo:

```bash
docker images -f dangling=true
```

Cleanup:

```bash
docker image prune
```

### 12.5 Don't Delete Rollback Images Blindly

Production mein old image versions rollback ke liye useful hoti hain.

Cleanup policy define karo ki kitne old releases preserve karne hain.

---

## 13. Interview Questions

**Q1. What is a Docker image tag?**

A Docker image tag is a human-readable reference used to identify a particular image variant or release.

**Q2. What happens if we don't specify a tag while pulling an image?**

Docker defaults to the `latest` tag.

```bash
docker pull nginx
```

Equivalent to:

```bash
docker pull nginx:latest
```

**Q3. Does `latest` always mean the newest image version?**

No. `latest` is a normal tag maintained by the image publisher. It does not guarantee that it points to the newest software release.

**Q4. Why should we avoid `latest` in production?**

Because its reference can change over time, which can result in unexpected deployments and make reproducibility difficult.

**Q5. What does `docker tag` do?**

It creates an additional reference to an existing image. It does not rebuild or modify the image.

**Q6. What are dangling images?**

Dangling images are untagged images that are not referenced by another image. They commonly occur after rebuilding images with the same tag.

**Q7. How do you list dangling images?**

```bash
docker images -f dangling=true
```

**Q8. How do you remove dangling images?**

```bash
docker image prune
```

**Q9. Difference between `docker image prune` and `docker image prune -a`?**

`docker image prune` removes dangling images, whereas `docker image prune -a` removes all unused images, including tagged images.

**Q10. Difference between Docker tag and digest?**

A tag is a mutable human-readable reference, while a digest identifies exact image content.

---

## 14. Practical Learning Checklist

- [ ] Understand Docker image tags.
- [ ] Understand default `latest` behaviour.
- [ ] Understand why `latest` is not guaranteed to be newest.
- [ ] Pull an image using an explicit version tag.
- [ ] List images using `docker images`.
- [ ] Create an additional tag using `docker tag`.
- [ ] Understand why two tags can share the same IMAGE ID.
- [ ] Understand how dangling images are created.
- [ ] List dangling images using the filter.
- [ ] Remove dangling images using `docker image prune`.
- [ ] Understand the difference between dangling and unused images.
- [ ] Understand image tags vs image digests.

---

## 15. Final Mental Model

```text
Docker Image
     |
     v
Repository + Tag
     |
     +---- nginx:latest
     |
     +---- nginx:1.28
     |
     +---- nginx:alpine


Image Rebuild
     |
     v
New Image ID
     |
     v
Existing Tag Moves to New Image
     |
     v
Old Image May Become Dangling
     |
     v
docker image prune
     |
     v
Dangling Image Cleanup
```

**One-line revision:**

- Tag = Image ka readable label/reference.
- Latest = Default tag, guaranteed newest release nahi.
- Versioned tag = Specific release ko identify karne ka better approach.
- Digest = Exact image content identification.
- Dangling image = Untagged aur unreferenced image.
- `docker image prune` = Dangling images cleanup.

---

## 16. Next Practical Checkpoint

Next practical mein hum actual commands execute karke verify karenge:

1. `nginx:latest` pull karna.
2. Specific version tag pull karna.
3. `docker tag` se additional tag create karna.
4. Same IMAGE ID verify karna.
5. Image rebuild/re-tagging ke baad dangling image inspect karna.
6. `docker image prune` execute karna.
7. `docker system df` se disk usage compare karna.

**Mentor Checkpoint:**

Suppose production mein tumhari application `product-api:latest` image se deploy hai. Developer ne ek naya build push kar diya aur `latest` ab new image ko point karta hai.

Tumhe rollback karna hai.

**Question:** Kya sirf `docker run product-api:latest` dobara execute karna reliable rollback strategy hai? Why or why not?
