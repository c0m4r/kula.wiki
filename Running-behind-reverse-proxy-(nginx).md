## kula

First set `trust_proxy: true` in config to allow reading X-Forwarded-Proto sent by nginx and display actual client IPs in logs.

```
# Web UI settings
web:
  (...)
  # Trust X-Forwarded-Proto headers from reverse proxies for the Secure cookie flag
  trust_proxy: true
```

## nginx

Simple reverse proxy configuration would look something like this:

```nginx
server {
    listen 80 ;
    listen [::]:80 ;
    server_name kula.localhost;

    location / {
        proxy_pass http://localhost:27960;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## nginx with rate limiting

More complex configuration with rate limiting and and separate location for websockets.

```nginx
# Nginx Configuration for Kula behind reverse proxy
# This configuration includes rate limiting, connection limits, and WebSocket support.

# 1. Define Rate Limiting Zones
# Limit requests: 10 requests per second with a burst of 20
limit_req_zone $binary_remote_addr zone=kula_req_limit:10m rate=10r/s;

# Limit connections: 5 simultaneous connections per IP
limit_conn_zone $binary_remote_addr zone=kula_conn_limit:10m;

upstream kula_backend {
    server 127.0.0.1:27960;
    keepalive 32;
}

server {
    listen 80;
    server_name kula.example.com; # Replace with your domain

    # Security Headers
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Content-Security-Policy "default-src 'self'; style-src 'self' fonts.googleapis.com; font-src fonts.gstatic.com; script-src 'self'; connect-src 'self' ws: wss:;" always;

    # Logging
    access_log /var/log/nginx/kula_access.log;
    error_log /var/log/nginx/kula_error.log;

    # Apply Connection Limits Globally for this Server
    limit_conn kula_conn_limit 5;
    limit_conn_status 429;

    location / {
        proxy_pass http[://]kula_backend; # Added [://] to avoid tool parsing issues
        proxy_http_version 1.1;
        
        # Standard Proxy Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        # Rate Limiting
        limit_req zone=kula_req_limit burst=20 nodelay;
        limit_req_status 429;
    }

    # WebSocket Support for real-time updates
    location /ws {
        proxy_pass http[://]kula_backend;
        proxy_http_version 1.1;

        # WebSocket Upgrade Headers
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSockets need longer timeouts to keep the connection alive
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;

        # Tightened Rate Limiting for WebSocket Upgrades
        limit_req zone=kula_req_limit burst=5 nodelay;
    }
}
```