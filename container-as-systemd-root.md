
# **Creating a systemd Service for a Podman Container(root)**

Podman is daemonless, so unlike Docker, it does not require a daemon to manage containers. However, you can still run Podman containers as **systemd services** for automatic startup, restart, and management.

---

## **1. Prerequisites**

* Podman installed (`podman --version`)
* Systemd installed (most modern Linux systems have it)
* A container image you want to run (e.g., `nginx:latest`)
* Root or user privileges depending on where you want the service

---

## **2. Method 1: Manually Creating a systemd Service**

### **Step 1: Create a Podman Container**

```bash
podman run -d --name mynginx -p 8080:80 nginx:latest
```

* `-d`: Run container in detached mode
* `--name mynginx`: Container name
* `-p 8080:80`: Map host port 8080 to container port 80

> Verify it's running:

```bash
podman ps
```

---

### **Step 2: Create a systemd Service File**

Systemd service files can be user-level or system-level.

* **System-level**: `/etc/systemd/system/mynginx.service`
* **User-level**: `~/.config/systemd/user/mynginx.service`

#### **Example service file**

```ini
[Unit]
Description=Podman Nginx Container
Documentation=man:podman(1)
After=network.target
Wants=network-online.target

[Service]
Restart=always
RestartSec=10
RemainAfterExit=yes

# Remove any existing container before starting
ExecStartPre=/usr/bin/podman rm -f mynginx || true

# Start, stop, reload
ExecStart=/usr/bin/podman run --name mynginx -p 8080:80 nginx:latest
ExecStop=/usr/bin/podman stop -t 10 mynginx
ExecReload=/usr/bin/podman restart -t 10 mynginx

# Timeout and logging
TimeoutStartSec=0
TimeoutStopSec=60
StandardOutput=journal
StandardError=journal
SyslogIdentifier=podman-mynginx

[Install]
WantedBy=multi-user.target

```

**Explanation:**

* `ExecStart`: Starts the container in attached mode for logs
* `ExecStop`: Stops the container gracefully
* `Restart`: Always restart the container if it fails
* `WantedBy`: Ensures the service starts at boot

---

### **Step 3: Reload systemd and Enable the Service**

```bash
# For system-level service
sudo systemctl daemon-reload
sudo systemctl enable mynginx
sudo systemctl start mynginx
sudo systemctl status mynginx
```

* `daemon-reload`: Reload systemd configuration
* `enable`: Enable service at boot
* `start`: Start the service immediately

---

### **Step 4: Verify**

```bash
systemctl status mynginx
podman ps
```

You should see the container running and managed by systemd.

---

## **3. Method 2: Using `podman generate systemd`**

Podman can automatically generate a systemd service file for a container.

### **Step 1: Run a Container**

```bash
podman run -d --name mynginx -p 8080:80 nginx:latest
```

---

### **Step 2: Generate the systemd Unit File**

* **User service**:

```bash
podman generate systemd --name mynginx --files --new
```

* **System service**:

```bash
sudo podman generate systemd --name mynginx --files --new --restart-policy=always
```

**Options:**

* `--name mynginx`: Container name
* `--files`: Generate a `.service` file
* `--new`: Generate for a container that may not exist yet (new container)
* `--restart-policy=always`: Set systemd restart policy

This creates a file like `container-mynginx.service` in the current directory.

---

### **Step 3: Move and Enable the Service**

```bash
# Move to systemd folder
sudo mv container-mynginx.service /etc/systemd/system/

# Reload and enable
sudo systemctl daemon-reload
sudo systemctl enable container-mynginx
sudo systemctl start container-mynginx
```

---

### **Step 4: Check the Status**

```bash
systemctl status container-mynginx
```

Podman will now manage the container automatically via systemd.

---

## **4. Tips and Best Practices**

1. **Use Named Volumes for Persistence**

```bash
podman run -d --name mynginx -p 8080:80 -v /srv/nginx:/usr/share/nginx/html nginx
```

2. **Logging**

   * Use `journalctl -u mynginx -f` to view logs
   * Avoid using `--rm` when generating systemd units (container must persist)

3. **User vs System Services**

   * **User service:** Runs as your user, no root required
   * **System service:** Runs as root, starts at boot for all users

4. **Restart Policies**

   * `--restart-policy=always` ensures the container restarts automatically
