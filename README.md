# 🌐 NGINX — Reverse Proxy & Load Balancer

A hands-on project demonstrating **NGINX** as a **reverse proxy** and **load balancer** in front of a Node.js/Express application cluster. Features HTTPS termination with self-signed SSL certificates and HTTP-to-HTTPS redirection, with the Node.js backend scaled to three instances via Docker Compose.

---

## 📁 Repository Structure

```
20.NGINX/
└── nginx/
    ├── nginx.conf                  # NGINX config: upstream, SSL, reverse proxy, HTTP redirect
    ├── nginx-selfsigned.crt        # Self-signed SSL certificate
    ├── nginx-selfsigned.key        # Private key for SSL certificate
    ├── docker-compose.yaml         # Spin up 3 Node.js backend instances (App1, App2, App3)
    ├── Dockerfile                  # Node.js app container image (node:14)
    ├── server.js                   # Express.js app — serves index.html, logs APP_NAME
    ├── index.html                  # Static HTML frontend
    └── package.json                # Node.js dependencies (express)
```

---

## 🏗️ Architecture

```
Client (Browser)
      │
      │ HTTPS :443
      ▼
  ┌─────────┐
  │  NGINX  │  ← SSL Termination (self-signed cert)
  │         │  ← HTTP :8080 → redirects to HTTPS (301)
  └────┬────┘
       │ Round-Robin Load Balancing
       ├──────────────────────────────┐
       │              │               │
       ▼              ▼               ▼
  App1 :3001     App2 :3002     App3 :3003
  (Node.js)     (Node.js)      (Node.js)
```

---

## 🛠️ Technologies & Tools

| Tool / Technology | Purpose |
|---|---|
| **NGINX** | Reverse proxy, load balancer, SSL termination |
| **NGINX `upstream`** | Round-robin load balancing across 3 Node.js instances |
| **SSL / TLS** | HTTPS with self-signed certificate (`openssl`) |
| **HTTP → HTTPS Redirect** | `301` redirect from port 8080 to 443 |
| **Node.js** | Backend runtime |
| **Express.js** | HTTP server framework serving the static frontend |
| **Docker** | Containerization of the Node.js application |
| **Docker Compose** | Orchestrates 3 independent app instances (App1/2/3) |

---

## 🚀 Quick Start

### 1. Generate a Self-Signed SSL Certificate (if needed)

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx-selfsigned.key \
  -out nginx-selfsigned.crt
```

### 2. Start the Node.js Backend Cluster

```bash
cd nginx-crash-course
docker compose up -d
```

This starts 3 Node.js containers:
- **App1** → `localhost:3001`
- **App2** → `localhost:3002`
- **App3** → `localhost:3003`

### 3. Run NGINX

Update `nginx.conf` with the correct paths to your SSL certificate and key, then start NGINX:

```bash
# macOS / Linux (with nginx installed)
nginx -c $(pwd)/nginx.conf

# Or with Docker
docker run -p 443:443 -p 8080:8080 \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf \
  -v $(pwd)/nginx-selfsigned.crt:/etc/nginx/ssl/nginx-selfsigned.crt \
  -v $(pwd)/nginx-selfsigned.key:/etc/nginx/ssl/nginx-selfsigned.key \
  nginx
```

### 4. Test

```bash
# HTTPS (accept self-signed cert warning)
curl -k https://localhost/

# HTTP (should redirect to HTTPS)
curl -v http://localhost:8080/
```

---

## 💡 Key NGINX Concepts Demonstrated

| Concept | Configuration |
|---|---|
| **Reverse Proxy** | `proxy_pass http://nodejs_cluster;` |
| **Load Balancing** | `upstream nodejs_cluster { server ...:3001; ... }` |
| **SSL Termination** | `listen 443 ssl;` + `ssl_certificate` directives |
| **HTTP Redirect** | `return 301 https://$host$request_uri;` |
| **Proxy Headers** | `proxy_set_header Host` / `X-Real-IP` forwarding |
