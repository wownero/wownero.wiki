## Clone Repo
`git clone https://github.com/wownero/wownero`

`cd wownero`

## Build Docker Image
`docker build --no-cache --network=host --build-arg NPROC=2 -t wownero .`

`docker images`

## Copy Files From Image to Host
`docker cp <containerId>:/data/ ~/wownero_docker`

## Run Container
`docker run -it --entrypoint /bin/bash <containerId>`