# Setting Up Nginx

1. Install **Nginx** (if it is not already installed on your system):

```sh
sudo apt-get install nginx
```

2. Create an Nginx Configuration File

- Run the following command to create a new **Nginx** configuration file:

```sh
sudo vim /etc/nginx/sites-available/**file_name**.conf
```

3. Add the Nginx Configuration
- Paste the following code into your newly created configuration file:

```nginx
server {
    server_name myapp.com;
    listen 80;
    listen [::]:80 default_server;

    location / {
        include proxy_params;
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

4. Enable the Nginx Server Block Configuration
- Run the following command to create a symbolic link from `sites-available` to `sites-enabled`:

```sh
sudo ln -s /etc/nginx/sites-available/**file_name** /etc/nginx/sites-enabled/
```

5. Create a Second Nginx Configuration File

- Run the following command to create another .conf file for the second application:

```sh
sudo vim /etc/nginx/sites-available/**file_name**.conf
```

6. Add the Nginx Configuration

- Paste the following code into your newly created configuration file:

```nginx
server {
    server_name myapp.com;
    listen 8080;
    listen [::]:8080 default_server;

    location / {
        include proxy_params;
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

7. Enable the Second Nginx Server Block Configuration

- Now, run the following command to enable the second `.conf` file:

```sh
sudo ln -s /etc/nginx/sites-available/second_file_name /etc/nginx/sites-enabled/
```

8. Test the Nginx Configuration

- Test the Nginx configuration to make sure everything is set up correctly:

```sh
sudo nginx -t
```

- If there are no errors, you will see a message like:

```sh
nginx: configuration file /etc/nginx/nginx.conf test is successful.
```

- If the test is successful, restart Nginx to apply the changes:

```sh
sudo service nginx restart
```

> [!IMPORTANT]
> ## Make sure that the ports in this Nginx configuration file are different from those in the first `.conf` file.
> Also, ensure that the port on which Nginx listens matches the Gunicorn port for this application.

```nginx
server {
    listen 8080;
    listen [::]:8080 default_server;
    location / {
        include proxy_params;
        proxy_pass http://127.0.0.1:9000;
     }
}
```
```nginx
server {
    listen 80;
    listen [::]:80 default_server;
    location / {
        include proxy_params;
        proxy_pass http://127.0.0.1:5000;
     }
}
```
> [!TIP]
> ## `.conf` file meaning

What does it do?<br/>
- Specifies the server domain name (mywebsite.com)

```nginx
server{ 
  server_name mywebsite.com;

```

What does it do?<br/>
- Tells Nginx that this config should serve the mywebsite.com website.<br/>
- If you want to support multiple domains (eg with www), you can add:<br/>
```nginx
server_name mywebsite.com www.myWebsite.com;
```

What does it do?<br/>
- `listen 80;` → Specifies that Nginx listens for HTTP requests on port `80`.
- `listen [::]:80 default_server;` → Supports IPv6 and makes this server the default (if domain is not found, this config is used).

```nginx
listen 80;
listen [::]:80 default_server;
```

What can be improved?<br/>
- Add automatic redirect to HTTPS to protect your site:
```nginx
server {
    listen 80;
    server_name mywebsite.com www.myWebsite.com;
    return 301 https://$host$request_uri;  # Redirects HTTP -> HTTPS
}

```

What does it do?<br/>
- `include proxy_params;` → Includes standard parameters for proxying (e.g. headers, logging).

```nginx
location / {
  include proxy_params;
}
```
- You don't have to specify this parameter and set it manually.

What can be improved?<br/>

- If your backend works with WebSocket (for example, chat or real-time updates), you can add:

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "Upgrade";
```
- This will allow WebSocket connections to work.

What does it do? <br/>
- All requests coming to `mywebsite.com` are redirected to a local backend server running on `127.0.0.1:5000`.

```nginx
proxy_pass http://127.0.0.1:5000;
```

- This is a typical case for applications on **Flask**, **Django**, **Express.js**, **FastAPI**, etc.

What can be improved?<br/>

- If you have multiple backend servers, you can set up load balancing:

```nginx
upstream backend {
  server 127.0.0.1:5000;
  server 127.0.0.1:5001;
  }

location / {
  proxy_pass http://backend;
  }
```
- This will distribute requests between two servers on ports `5000` and `5001`.

What does it do?<br/>

- `proxy_set_header Host $host;` → Passes the `Host` header so that the backend knows which domain the request came to.
- `proxy_set_header X-Real-IP $remote_addr;` → Passes the user's real IP (otherwise the backend only sees `127.0.0.1`).

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
```

What can be improved?<br/>
- If you use Cloudflare or another CDN, add:

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```
- This will help the backend get the **original IP** of the users, and not the **Cloudflare IP**.

> [!WARNING]
> ## What else can be added?<br/>

### 1. HTTPS (SSL) for security<br/>

- If you use **Let’s Encrypt**, add certificates:

```nginx
server {
    listen 443 ssl;
    server_name mywebsite.com www.myWebsite.com;

    ssl_certificate /etc/letsencrypt/live/mywebsite.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/myWebsite.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:5000;
    }
}

```

** What will it give?**<br/>
- Protects user data (logins, passwords, payments).
- Improves SEO (Google loves HTTPS).

### 2. Caching static files<br/>
- If you have static files (images, styles, JS), you can set up caching:

```nginx
location /static/ {
    root /var/www/mywebsite;  # Path to files
    expires 30d;  # The browser caches files for 30 days
    add_header Cache-Control "public, max-age=2592000";
}
```

** What will this give?**
- It will speed up page loading.
- It will reduce the load on the server.

### 3. Gzip compression for fast loading<br/>

- Add:

```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1000;
```

** What will this give?**
- Reduce the size of downloaded files.
- Speed ​​up page loading.

### 4. Rate Limit<br/>

- If you want to protect yourself from DDoS attacks, add a request limit:

```nginx
limit_req_zone $binary_remote_addr zone=limit:10m rate=5r/s;

server {
    location / {
        limit_req zone=limit burst=10;
        proxy_pass http://127.0.0.1:5000;
    }
}
```

** What will this give?**
- Will limit the number of requests to 5 requests per second.
- Will protect the server from bots and overload.

> [!NOTE]
> ## Commands with `systemctl` for working with services:

- `systemctl start <service>` — starts the specified service.<br/> 
- `systemctl stop <service>` — stops the specified service.<br/>
- `systemctl restart <service>` — restarts the service.<br/>
- `systemctl status <service>` — Displays the current service status.<br/>
- `systemctl enable <service>` — Enables automatic service startup at system startup.<br/>
- `systemctl disable <service>` — Disables autostart of the service.<br/>
- `systemctl is-enabled <service>` — checks if the service autostart is enabled.<br/>

> [!IMPORTANT]
> ## Result

As a result, our configuration is working, but there is always room for improvement.

| Feature                     | Benefit                               |
|-----------------------------|--------------------------------------|
| 🔒 **HTTPS (SSL)**          | Protects the site, improves SEO     |
| 🚀 **Static file caching**   | Speeds up loading                    |
| 📉 **Gzip compression**      | Reduces traffic usage                |
| 🛡 **Request limiting**      | Protects against bots                |
| ⚖ **Load balancing**        | Supports multiple servers            |

