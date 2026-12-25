# Command injection lab

Hint: the page runs `ping` for you. Make it run a second command and read `/flag.txt`.

## Build the image

Run this in the `lab-03` folder:

```bash
docker build -t rce-lab .
```

## Run the container

```bash
docker run -d --rm -p 127.0.0.1:8081:80 --name rce-challenge rce-lab
```

Open http://localhost:8081.

## Stop it

```bash
docker stop rce-challenge
```
