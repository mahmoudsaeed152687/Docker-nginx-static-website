# Docker Nginx Static Website

A simple Docker project that demonstrates how to serve a static HTML page using an Nginx container with a bind mount.

## Objective

- Create a host directory.
- Create an `index.html` file.
- Run an Nginx container.
- Mount the host directory into the container.
- Expose the application on port `8080`.
- Access the website from a web browser.

## Project Structure

```
.
├── README.md
└── website/
    └── index.html
```

## Prerequisites

- Docker installed

## Create the Website Directory

```bash
mkdir website
cd website
```

## Create index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Home Page</title>
</head>
<body>
  <h1> Hello i'm trying to Deploy A Simple HTML Web Page Using Nginx< /h1>
  <p>Regards,</p>
  <p>Mahmoud Saeed</p>
  <a href="www.linkedin.com/in/mahmoud-saeed-7a37993a7" target="_blank">Connect with Me</a>
</body>
</html>
```

## Run the Nginx Container

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  -v /home/ubuntu/website:/usr/share/nginx/html \
  nginx
```

## Verify

Open your browser and visit:

```
http://localhost:8080
```

## Useful Commands

### Check running containers

```bash
docker ps
```

### Stop the container

```bash
docker stop web
```

### Remove the container

```bash
docker rm web
```

## Notes

- The website directory is mounted into the container using a **bind mount**.
- Any changes made to `index.html` on the host are reflected immediately inside the container without rebuilding the image.

## Learning Outcomes

- Docker containers
- Port mapping
- Bind mounts (Volumes)
- Running Nginx
- Serving static web content

## Author

**Mahmoud Saeed**
