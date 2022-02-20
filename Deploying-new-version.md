## How to deploy new version

### 1. create new image
`docker build -t dorinr/multiplayer-service:<VERSION_NUMBER> .`

### 2. (optional) run the image locally to check for issues
`docker run -p 4000:8080 -d dorinr/multiplayer-service:<VERSION_NUMBER>`

### 3. push the image to docker hub
`docker push dorinr/multiplayer-service:<VERSION_NUMBER>`

### 4. ssh into vps
`ssh root@<VPS_ADDRESS>`

### 5. pull image from docker hub
`docker pull dorinr/multiplayer-service:<VERSION_NUMBER>`

### 6. retag the image to match the app
`docker tag dorinr/multiplayer-service:<VERSION_NUMBER> dokku/multiplayer-service:<VERSION_NUMBER>`

### 7. deploy new version
`dokku tags:deploy multiplayer-service <VERSION_NUMBER>`
