# SQL injection lab

Goal: log in as admin without knowing the password.

## Build the image

Run this in the `lab-05` folder:

```bash
docker build -t sqli-lab .
```

## Run the container

```bash
docker run -d --rm -p 127.0.0.1:8083:80 --name sqli-challenge sqli-lab
```

Open http://localhost:8083.

## Stop it

```bash
docker stop sqli-challenge
```
