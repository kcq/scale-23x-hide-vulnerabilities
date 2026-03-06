# Containerized Node.js Demo App

## Demo App Endpoints

* `/ping?url=domain_to_ping`
* `/services?name=service_name_to_check` <- exploitable endpoint because of the vulnerable `systeminformation` dependency

## Build Demo App Container

`docker build -t mintoolkit/scale-node-demo-app:latest .`

## Run Original Demo App Container

`docker run -it --rm -p 1300:1300 --name demoapp --init mintoolkit/scale-node-demo-app:latest`

## Explore Demo App Container

https://ima.ge.cx/mintoolkit/scale-node-demo-app:latest

## Explore Obfuscated Demo App Container

https://ima.ge.cx/mintoolkit/scale-node-demo-app:latest.obfuscated

## Explore Obfuscated Demo App Container (with Empty Package Names)

https://ima.ge.cx/mintoolkit/scale-node-demo-app:latest.obfuscated.names-empty

## Explore Obfuscated Demo App Container (with Mutated Package Names)

https://ima.ge.cx/mintoolkit/scale-node-demo-app:latest.obfuscated.names-random

