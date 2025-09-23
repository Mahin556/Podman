
# **Running Podman Containers as a Non-Root User with Systemd**

---

## **1. Prerequisites**

* Podman installed
* Systemd installed
* User privileges (non-root)
* Container image (e.g., `nginx:latest`)

---

## **2. Enable Linger for Non-Root User**

By default, **systemd user services stop when the user logs out**. To allow the user service to run in the background even when logged out:

```bash
# Enable linger for the current user
loginctl enable-linger $(whoami)
```

> **Check status:**

```bash
loginctl show-user $(whoami) | grep Linger
# Should show: Linger=yes
```

---

## **3. Method 1: Manually Creating a User-Level systemd Service**

### **Step 1: Run the Podman Container (Optional)**

```bash
podman run -d --name mynginx -p 8080:80 nginx:latest
```

---

### **Step 2: Create the User-Level Service File**

* Location: `~/.config/systemd/user/mynginx.service`

```ini
[Unit]
Description=Podman Nginx Container
After=network.target

[Service]
Restart=always
ExecStart=/usr/bin/podman start -a mynginx
ExecStop=/usr/bin/podman stop -t 10 mynginx
ExecReload=/usr/bin/podman restart -t 10 mynginx
TimeoutStartSec=0

[Install]
WantedBy=default.target
```

> Notes:

* `WantedBy=default.target` ensures it starts with the user session.
* Use **full path** to `podman` (`which podman`) in ExecStart/Stop if necessary.

---

### **Step 3: Reload Systemd User Daemon and Enable Service**

```bash
# Reload systemd user daemon
systemctl --user daemon-reload

# Enable service at boot (for user)
systemctl --user enable mynginx

# Start service now
systemctl --user start mynginx

# Check status
systemctl --user status mynginx
```

---

### **Step 4: Logs**

```bash
journalctl --user-unit=mynginx -f
```

---

## **4. Method 2: Using `podman generate systemd` for Non-Root User**

Podman can auto-generate user-level systemd files.

### **Step 1: Run the Container**

```bash
podman run -d --name mynginx -p 8080:80 nginx:latest
```

---

### **Step 2: Generate the Systemd User Service**

```bash
podman generate systemd --name mynginx --files --new
```

* This creates `container-mynginx.service` in the current directory.

---

### **Step 3: Move the Service File to User Systemd Directory**

```bash
mkdir -p ~/.config/systemd/user
mv container-mynginx.service ~/.config/systemd/user/mynginx.service
```

---

### **Step 4: Reload, Enable, and Start**

```bash
systemctl --user daemon-reload
systemctl --user enable mynginx
systemctl --user start mynginx
systemctl --user status mynginx
```

> With **linger enabled**, this service will continue to run even after logout.

---

## **5. Verify Linger**

```bash
loginctl user-status $(whoami)
# Should show Linger: yes
```

---

## **6. Tips for Non-Root Podman Services**

1. **Ports <1024 require root** → Use ports ≥1024 (like 8080, 8443)
2. **Persistent Volumes** → Map to your user folder (`-v ~/data:/data`)
3. **Check logs**:

```bash
journalctl --user-unit=mynginx -f
```

4. **Stopping the service**:

```bash
systemctl --user stop mynginx
```
