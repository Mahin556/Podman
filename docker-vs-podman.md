# 🧑‍💻 Exercise: Exploring Rootlessness & Daemonlessness in Docker vs Podman
---

## **Part 1: Environment Setup**

1. **Install Docker** (if not already installed)

   ```bash
   sudo apt-get update -y
   sudo apt-get install -y docker.io
   sudo systemctl enable --now docker
   docker --version
   ```

   Verify Docker daemon is running:

   ```bash
   systemctl status docker
   ```

2. **Install Podman**

   ```bash
   sudo apt-get -y install podman
   podman --version
   ```

   Verify Podman info:

   ```bash
   podman info
   ```

---

## **Part 2: Daemonless Exploration**

### Step 1: Check background daemons

* **Docker**

  ```bash
  ps -ef | grep dockerd
  ```

  👉 You should see a **dockerd** process running (the daemon).
  Stop Docker:

  ```bash
  sudo systemctl stop docker
  docker ps   # will fail since daemon is down
  ```

* **Podman**

  ```bash
  ps -ef | grep podman
  ```

  👉 No persistent daemon process. Podman is client-only.
  Run:

  ```bash
  podman ps   # works fine even without background service
  ```

### Step 2: Run containers(non-root user

* **Docker**

  ```bash
  docker run -d --name d-nginx -p 8080:80 nginx
  docker ps
  curl http://localhost:8080
  ```
  switch to other user and run `ps -ef | grep nginx` you'll see nginx container running as root.
  Run `docker ps` you'll see nginx container running.

* **Podman**

  ```bash
  podman run -d --name p-nginx -p 8081:80 nginx
  podman ps
  curl http://localhost:8081
  ```
  switch to other user and run `ps -ef | grep nginx` you'll see nginx container running as non-root user(that run nginx container).
  Run `docker ps` you will not see any nginx container running.

👉 Compare: Docker depends on `dockerd`, Podman spawns container processes directly.

---

## **Part 3: Rootless Exploration**

### Step 1: Try running as non-root

* **Docker (non-root fails by default)**

  ```bash
  logout  # switch to non-root user if not already
  docker ps
  ```

  👉 Error: permission denied (needs `sudo` unless you add user to `docker` group, which is still not truly rootless).

* **Podman (rootless works natively)**

  ```bash
  podman run -d --name rootless-nginx -p 8082:80 nginx
  podman ps
  curl http://localhost:8082
  ```

  👉 Works without root privileges.

### Step 2: Inspect container process ownership

* **Docker (root-owned processes)**

  ```bash
  ps -ef | grep nginx
  ```

  👉 The containerized processes run as **root on host**.

* **Podman rootless (user-owned processes)**

  ```bash
  ps -ef | grep nginx
  ```

  👉 The processes are owned by your **non-root user**.

---

## **Part 4: Networking Differences**

1. **Docker networking** (managed by `dockerd`)

   ```bash
   docker network ls
   docker inspect bridge
   ```

2. **Podman networking (rootless)** uses `slirp4netns` (user-mode networking).

   ```bash
   podman network ls
   podman inspect rootless-nginx
   ```

👉 Compare: Docker uses system-level bridges + iptables, Podman rootless uses user-space networking.

---

## **Part 5: Cleanup**

* Docker:

  ```bash
  docker stop d-nginx
  docker rm d-nginx
  sudo systemctl stop docker
  ```
* Podman:

  ```bash
  podman stop -a
  podman rm -a
  ```
---
---

## **1. Run Nginx with Docker**

```bash
docker run -d --name d-nginx -p 8080:80 nginx
```

### Find the process

```bash
ps -ef | grep nginx
```

✅ *Expected output (example)*:

```
root     12345  12300  0 00:01 ? 00:00:00 nginx: master process nginx -g daemon off;
systemd+ 12367 12345  0 00:01 ? 00:00:00 nginx: worker process
```

👉 Notice:

* Owner = **root**
* Parent PID (PPID) is inside Docker’s container namespace, controlled by **dockerd**.

### Verify parent process tree

```bash
pstree -s $(pgrep -u root nginx)
```

✅ You’ll see:

```
systemd ── dockerd ── containerd-shim ── nginx
```

---

## **2. Run Nginx with Podman (rootless)**

```bash
podman run -d --name p-nginx -p 8081:80 nginx
```

### Find the process

```bash
ps -ef | grep nginx
```

✅ *Expected output (example)*:

```
youruser  23456  23400  0 00:02 ? 00:00:00 nginx: master process nginx -g daemon off;
youruser  23478  23456  0 00:02 ? 00:00:00 nginx: worker process
```

👉 Notice:

* Owner = **your non-root user**
* No `dockerd` or `containerd-shim` in the chain.

### Verify parent process tree

```bash
pstree -s $(pgrep -u $USER nginx)
```

✅ You’ll see:

```
systemd ── podman ── nginx
```

---

## **3. Extra Confirmation: Check Container Runtime**

* For Docker:

```bash
docker inspect d-nginx --format '{{.State.Pid}}'
```

Then:

```bash
ls -l /proc/$(docker inspect d-nginx --format '{{.State.Pid}}')/exe
```

👉 Shows containerized Nginx process under Docker’s runtime.

* For Podman:

```bash
podman inspect p-nginx --format '{{.State.Pid}}'
ls -l /proc/$(podman inspect p-nginx --format '{{.State.Pid}}')/exe
```

👉 Shows Nginx process **directly owned by your user**.

---

🔑 **Takeaway**:

* Docker: Nginx runs under **dockerd → containerd → shim**, owned by **root**.
* Podman: Nginx runs as a **direct child process of your user**, no central daemon.



### References
- https://spacelift.io/blog/podman-vs-docker
- https://www.geeksforgeeks.org/devops/podman-vs-docker/
- https://www.datacamp.com/blog/docker-vs-podman
