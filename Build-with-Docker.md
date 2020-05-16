## Clone Repo
`git clone https://github.com/wownero/wownero`

`cd wownero`

## Build Docker Image
`docker-machine start`

`docker-machine env`

`eval $(docker-machine env)`

`docker build --no-cache --network=host --build-arg NPROC=2 -t wownero:master .`

`docker images`

## Run Container
`docker run -it --entrypoint /bin/bash <IMAGE ID>`

`docker ps`

## Copy Files From Container to Host
`docker cp <Container Id>:/data/ ~/wownero_docker`

## Deleted Image

`docker rmi <IMAGE ID> -f`
