
This is a Node.js application using Express to run inside a Docker container.

## Prerequisites
- [Node.js] --> for local run
- [Docker] --> for containerization

## Local run
```bash
npm install
node app.js
```
Then go to [http://localhost:3000](http://localhost:3000)

## Docker Usage
1. Build the Docker image:
   ```bash
   docker build -t node-docker-app .
   ```
2. Run the container:
   ```bash
   docker run -p 3000:3000 node-docker-app
   ```
