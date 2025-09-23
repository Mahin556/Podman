## **What is Linger?**

**Linger** is a **systemd feature** that allows **user-level services to continue running even after the user has logged out**.

By default:

* **User services stop when the user logs out.**
* This is because systemd terminates the user session when it ends.

With **linger enabled**:

* The user’s **systemd user instance keeps running** even after logout.
* Services marked as `--user` or installed under `~/.config/systemd/user/` can continue to run in the background.
* This is particularly useful for **long-running containers, background jobs, or timers** for non-root users.

---

### **How to Enable Linger**

```bash
loginctl enable-linger <username>
```

Example for current user:

```bash
loginctl enable-linger $(whoami)
```

> You can check the status with:

```bash
loginctl show-user $(whoami) | grep Linger
# Output: Linger=yes
```

---

### **Why Linger is Useful for Podman**

* Podman is daemonless, so **non-root containers rely on user services** to stay alive.
* Without linger, **a non-root Podman container service will stop** when the user logs out.
* With linger enabled, you can run **systemd user services for Podman containers** that start at boot and persist even when no user is logged in.

---

### **Analogy**

Think of **linger** like telling systemd:

> “Keep this user’s background processes alive even if they leave the computer.”

Without linger → services die when you log out.
With linger → services keep running.
