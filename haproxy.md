---

# 🧪 LAB: HAProxy Load Balancing with Two Web Servers (CentOS 9)

---

## 🧱 Lab Topology



<img width="600" height="296" alt="image" src="https://github.com/user-attachments/assets/d79b9b39-8b68-40af-9117-ef9ac5baac21" />

<img width="600" height="222" alt="image" src="https://github.com/user-attachments/assets/495d5a38-76d6-45c1-9ded-ae6e76c24f20" />

```
                Client
                   |
                   v
          HAProxy (192.168.1.20)
                   |
  +----------------+------------------+
  |                                   |
WebServer1                       WebServer2
192.168.1.21                     192.168.1.22
```


---

## 📌 Lab Objective

* Configure **2 Apache backend servers**
* Install and configure **HAProxy**
* Route traffic using **round-robin**
* Verify backend switching using **browser & curl**
* View **HAProxy stats page**

---
---

## 🖥️ Node Details

| Role       | Hostname       | IP Address   |
| ---------- | -------------- | ------------ |
| HAProxy    | haproxy-server | 192.168.1.20 |
| Web Server | webserver1     | 192.168.1.21 |
| Web Server | webserver2     | 192.168.1.22 |

---
---

# 🖥️ LAB-1: Web Server 1 Configuration

### 📌 Objective

* Install Apache
* Serve a unique webpage to identify traffic routing

---

## Step 1: Install Apache

```bash
dnf install httpd -y
```

---

## Step 2: Start & Enable Apache

```bash
systemctl enable --now httpd
systemctl status httpd
```

### ✅ Expected Output

```
Active: active (running)
```

---

## Step 3: Configure Web Page

```bash
echo "<html><body>
<h1>Hello! This is WebServer-1</h1>
<p>Hostname: $(hostname)</p>
<p>IP Address: $(hostname -I)</p>
</body></html>" > /var/www/html/index.html
```

---

## Step 4: Open Firewall

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

---

## Step 5: Test Locally

```bash
curl http://localhost
```

### ✅ Expected Output

```
Hello! This is WebServer-1
Hostname: webserver1
IP Address: 192.168.1.21
```

---

# 🖥️ LAB-2: Web Server 2 Configuration

### 📌 Objective

* Install Apache
* Serve a different webpage to verify load balancing

---

## Step 1: Install Apache

```bash
dnf install httpd -y
```

---

## Step 2: Start & Enable Apache

```bash
systemctl enable --now httpd
systemctl status httpd
```

---

## Step 3: Configure Web Page

```bash
echo "<html><body>
<h1>Hello! This is WebServer-2</h1>
<p>Hostname: $(hostname)</p>
<p>IP Address: $(hostname -I)</p>
</body></html>" > /var/www/html/index.html
```

---

## Step 4: Open Firewall

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

---

## Step 5: Test Locally

```bash
curl http://localhost
```

### ✅ Expected Output

```
Hello! This is WebServer-2
Hostname: webserver2
IP Address: 192.168.1.22
```

---

# ⚖️ LAB-3: HAProxy Configuration (Load Balancer)

### 📌 Objective

* Load balance traffic using round-robin
* Route requests to WebServer-1 and WebServer-2

---

## Step 1: Install HAProxy

```bash
dnf install epel-release -y
dnf install haproxy -y
haproxy -v
```

---

## Step 2: Backup Configuration

```bash
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak
```

---

## Step 3: Edit Configuration

```bash
vi /etc/haproxy/haproxy.cfg
```

### ✅ HAProxy Configuration

```cfg
global
    log /dev/log local0
    maxconn 2000

defaults
    log global
    mode http
    timeout connect 5s
    timeout client  50s
    timeout server  50s

frontend HAProxy_Server
    bind 192.168.1.20:80
    option http-server-close
    option forwardfor
    stats uri /haproxy?stats
    default_backend Apache_Backend

backend Apache_Backend
    balance roundrobin
    option httpchk
    server web1 192.168.1.21:80 check
    server web2 192.168.1.22:80 check
```

---

## Step 4: Validate Configuration

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg
```

### ✅ Expected Output

```
Configuration file is valid
```

---

## Step 5: Start & Enable HAProxy

```bash
systemctl enable --now haproxy
systemctl status haproxy
```

---

## Step 6: Open Firewall

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

---

# 🔍 LAB-4: Verify Load Balancing

### Browser Test

Open:

```
http://192.168.1.20
```

### Refresh multiple times

#### Output 1:

```
Hello! This is WebServer-1
```

#### Output 2:

```
Hello! This is WebServer-2
```

✔ Traffic is **round-robin balanced**

---

### Curl Test

```bash
curl http://192.168.1.20
```

Repeated runs will alternate output.

---

# 📊 LAB-5: HAProxy Stats Page

Open:

```
http://192.168.1.20/haproxy?stats
```

### You Can See:

* Backend health
* Request counters
* Server UP/DOWN status

---

# 🧪 Bonus Test (Failover)

```bash
systemctl stop httpd   # on WebServer-2
```

```bash
curl http://192.168.1.20
```

✔ Traffic continues via WebServer-1 only

---

## 🎯 Lab Completion Checklist

✅ WebServer-1 configured
✅ WebServer-2 configured
✅ HAProxy load balancing
✅ Health checks working
✅ Failover tested

---

