# File upload lab

Goal: get the server to run a file you uploaded, then read `/flag.txt`.

## Build the image

Run this in the `lab-04` folder:

```bash
docker build -t upload-lab .
```

## Run the container

```bash
docker run -d --rm -p 127.0.0.1:8082:80 --name upload-challenge upload-lab
```

Open http://localhost:8082.

## Stop it

```bash
docker stop upload-challenge
```
