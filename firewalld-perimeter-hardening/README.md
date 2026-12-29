
# Dynamic Ingress Traffic Control & Perimeter Hardening

## 1. Project Overview

This project focuses on configuring and securing Linux firewall infrastructure using **firewalld** on Red Hat Enterprise Linux (RHEL) and Ubuntu.

The main goal is to establish a secure perimeter firewall, manage inbound traffic, configure trusted network zones, and ensure firewall policies persist across system reloads and reboots.

## 2. Objectives

- Inspect and manage the firewalld daemon.
- Understand firewall zones and network interface bindings.
- Configure runtime service and port rules.
- Remove unauthorized ingress exceptions.
- Apply permanent firewall configurations.
- Verify firewall policies after reload operations.
- Establish a final production web server firewall baseline.

## 3. Environment & Requirements

| Component | Description |
|---|---|
| Operating Systems | RHEL / Ubuntu |
| Firewall Management | firewalld |
| Service Management | systemd |
| Command Line | Bash |
| Web Services | HTTP / HTTPS |
| Custom Application Port | 8080/TCP |

### Package Installation

**Ubuntu:**
```bash
sudo apt update
sudo apt install firewalld
```

**RHEL:**
```bash
sudo dnf install firewalld
```

---

## 4. Practical Implementation

### Part 1: Inspect firewalld Daemon State

**Task 1: Verify installation and service status.**

Check package installation:

Ubuntu:
```bash
dpkg -s firewalld
```

RHEL:
```bash
rpm -q firewalld
```

Inspect service status:
```bash
sudo systemctl status firewalld
```

Start and enable the service:
```bash
sudo systemctl start firewalld
sudo systemctl enable firewalld
```

Verify:
```bash
sudo systemctl is-active firewalld
sudo systemctl is-enabled firewalld
```

### Part 2: Audit Firewall Trust Zones

**Task 2: Inspect available zones and active configurations.**

Display available zones:
```bash
sudo firewall-cmd --get-zones
```

Identify active zones and interfaces:
```bash
sudo firewall-cmd --get-active-zones
```

Display the default zone:
```bash
sudo firewall-cmd --get-default-zone
```

Inspect the active zone configuration:

Replace `public` with the actual active zone:
```bash
sudo firewall-cmd --zone=public --list-all
```

### Part 3: Runtime Service Rule Injection

**Task 3: Temporarily allow HTTP traffic.**

Add HTTP service:
```bash
sudo firewall-cmd --zone=public --add-service=http
```

Verify:
```bash
sudo firewall-cmd --zone=public --list-services
```

Expected service: `http`

### Part 4: Runtime Port Rule Injection

**Task 4: Allow inbound TCP traffic on port 8080.**

Add the custom port:
```bash
sudo firewall-cmd --zone=public --add-port=8080/tcp
```

Verify:
```bash
sudo firewall-cmd --zone=public --list-ports
```

Expected output:
```text
8080/tcp
```

### Part 5: Ingress Rule Revocation

**Task 5: Remove the temporary HTTP exception.**

Remove HTTP service:
```bash
sudo firewall-cmd --zone=public --remove-service=http
```

Verify:
```bash
sudo firewall-cmd --zone=public --list-services
```

Confirm that HTTP is no longer listed.

### Part 6: Persistent Policy Configuration

**Task 6: Permanently allow HTTPS traffic.**

Add HTTPS permanently:
```bash
sudo firewall-cmd --permanent --zone=public --add-service=https
```

Reload firewalld:
```bash
sudo firewall-cmd --reload
```

Verify:
```bash
sudo firewall-cmd --zone=public --list-services
```

Confirm that HTTPS appears in the runtime configuration.

### Part 7: RHEL Administration Practice

Execute the firewall lifecycle workflow on a RHEL system.

Inspect active zones:
```bash
sudo firewall-cmd --get-active-zones
```

Inspect configuration:
```bash
sudo firewall-cmd --zone=public --list-all
```

Manage runtime service exceptions:
```bash
sudo firewall-cmd --zone=public --add-service=http
sudo firewall-cmd --zone=public --add-service=https
sudo firewall-cmd --zone=public --remove-service=http
```

Manage custom ports:
```bash
sudo firewall-cmd --zone=public --add-port=8080/tcp
```

Apply permanent modifications:
```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
```

Reload and verify:
```bash
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```

---

## 5. Final Challenge: Complete Web Tier Perimeter Hardening

### Target Policy

The final firewall baseline must contain:

**Allowed Services:**
- SSH
- HTTP
- HTTPS

**Allowed Ports:**
- 8080/TCP

### Step 1: Apply Permanent Rules

Allow SSH:
```bash
sudo firewall-cmd --permanent --zone=public --add-service=ssh
```

Allow HTTP:
```bash
sudo firewall-cmd --permanent --zone=public --add-service=http
```

Allow HTTPS:
```bash
sudo firewall-cmd --permanent --zone=public --add-service=https
```

Allow custom TCP port 8080:
```bash
sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp
```

### Step 2: Reload Firewall

Apply permanent configurations to the runtime environment:
```bash
sudo firewall-cmd --reload
```

### Step 3: Verify Active Zone Configuration

Inspect all active zone parameters:
```bash
sudo firewall-cmd --zone=public --list-all
```

Verify allowed services:
```bash
sudo firewall-cmd --zone=public --list-services
```

Expected services:
```text
http https ssh
```

Verify allowed ports:
```bash
sudo firewall-cmd --zone=public --list-ports
```

Expected output:
```text
8080/tcp
```

### Step 4: Final Reload and Audit

Perform a final reload:
```bash
sudo firewall-cmd --reload
```

Verify the final configuration:
```bash
sudo firewall-cmd --zone=public --list-all
```

Expected policy:

```text
public (active)
  services: http https ssh
  ports: 8080/tcp
```

*Note: The actual output may contain additional system-specific fields. Review and remove any unauthorized exceptions if the intended policy requires an exact allowlist.*

---

## 6. Important Concepts Learned

| Command / Concept | Purpose |
|---|---|
| `systemctl start` | Start a service |
| `systemctl enable` | Enable automatic startup |
| `--get-zones` | Display available firewall zones |
| `--get-active-zones` | Display active zones and interfaces |
| `--add-service` | Allow a predefined service |
| `--remove-service` | Remove a service exception |
| `--add-port` | Allow a specific port |
| `--remove-port` | Remove a port exception |
| `--permanent` | Save persistent firewall changes |
| `--reload` | Apply permanent configurations to runtime |
| `--list-all` | Display detailed zone configuration |

### Runtime vs Permanent Configuration

**Runtime Configuration:**
- Applied immediately.
- Temporary.
- Can be lost after a firewall reload or restart.

**Permanent Configuration:**
- Saved to disk.
- Survives firewall reloads and system reboots.
- Requires a reload to apply changes to the runtime configuration.

---

## 7. Security Considerations

- Only allow services and ports required by the application.
- Keep SSH access restricted to trusted management networks where possible.
- Use HTTPS to secure web traffic.
- Remove unnecessary ingress exceptions.
- Verify permanent rules after every configuration change.
- Remember that firewall rules alone do not guarantee that the corresponding application services are running securely.

## 8. Conclusion

Through this practical lab, I gained hands-on experience with Linux firewall administration using firewalld.

I practiced managing firewall zones, configuring inbound traffic rules, controlling custom application ports, removing unnecessary service exceptions, and implementing persistent firewall policies.

The final challenge demonstrated how to establish and audit a production-oriented web server firewall baseline on Linux systems.
