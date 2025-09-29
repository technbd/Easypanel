## Easypanel: 

Easypanel is a modern, developer-friendly server control panel that makes it easy to deploy and manage applications, websites, and databases without dealing directly with complicated server administration tasks. Think of it as a lightweight alternative to cPanel, Plesk, or RunCloud, but built with containers (Docker) at its core.



### Key Features:
- **Docker-based** – Everything runs in containers, making apps isolated, portable, and easy to update.
- **App templates** – Deploy apps like WordPress, Next.js, Laravel, Node.js, Python, PHP, and more in a few clicks.
- **Databases** – Supports MySQL, PostgreSQL, MongoDB, Redis, etc., with automatic setup.
- **Reverse proxy & SSL** – Built-in Traefik for domain management and automatic Let’s Encrypt SSL certificates.
- **Git integration** – Deploy directly from GitHub/GitLab repositories.
- **Custom apps** – Define your own Docker Compose configuration.
- **Multi-tenancy** – Manage multiple projects and apps from the same panel.
- **Developer-focused UI** – Simple, modern, and less bloated than traditional hosting panels.


### Use Cases: 
- Hosting web apps (Node.js, Python, PHP, etc.).
- Running WordPress or headless CMS.
- Deploying staging/production environments easily.
- Managing multiple sites with automatic SSL.
- Lightweight alternative to cPanel/Plesk without vendor lock-in.



### Requirements:
- Linux Server (preferably Ubuntu)
- At least 2GB of RAM
- Port 80 and 443 must be available and not blocked by your firewall.



### Manual Installation:

Easypanel is powered by Docker, so you need to install it first. Most cloud providers have server images that come with Docker preinstalled.

```
curl -sSL https://get.docker.com | sh
```



_Next, you need to install Easypanel by executing the following command:_
```
docker run --rm -it -v /etc/easypanel:/etc/easypanel -v /var/run/docker.sock:/var/run/docker.sock:ro easypanel/easypanel setup
```



#### Resetting the Password:
```
docker run --rm -it -v /etc/easypanel:/etc/easypanel -v /var/run/docker.sock:/var/run/docker.sock:ro easypanel/easypanel reset-password
```




### Verify:

```
docker node ls
```


```
docker service ls
```


```
docker service ps <service_name>
```






### Access the Easypanel UI:

Open your browser and go to: `http://<your-server-ip>:3000`






### Author:
- **Name:** Technbd   


### License:
This project is licensed under the **MIT** License.

