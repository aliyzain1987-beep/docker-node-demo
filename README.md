# Docker Node Demo

A minimal Node.js HTTP server running in Docker.

## Build

```bash
docker build -t node-demo:1.1 .
```

## Run

```bash
docker run -d --name node-demo-container -p 3000:3000 node-demo:1.1
```

## Test

```bash
curl http://localhost:3000
```

Expected response:

```text
Hello from Node in Docker version 1.1!
```

## Build cache observation

After changing `index.js`, Docker reused the cached `FROM` and `WORKDIR` layers. The `COPY index.js .` layer and the following layers were rebuilt.
