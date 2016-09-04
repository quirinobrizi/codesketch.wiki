## Docker Client Integration

When using default Codesketch, in general a self signed, certificates you are required to add your certificate to the default certificate chain in order for Docker to be able to operate with your private registry.

This can be achieved using the following steps:
 
### Debian based systems
* Copy Codesketch certificate (/path/to/codesketch/nginx/certs/codesketch.crt) to `/usr/local/share/ca-certificates/`
* Update you certificate autority issuing as a priviledged user the following command `update-ca-certificates`
* Restart docker daemon `service docker restart`

## Docker Swarm Integration

In order to be able to pull images from your provate repository add the `--engine-insecure-registry codesketch.internal` option when create your swarm master or node using docker machine.

    docker-machine create --engine-insecure-registry codesketch.internal -d virtualbox --swarm \
                --swarm-discovery="consul://$(docker-machine ip consul):8500" \
                --engine-opt="cluster-store=consul://$(docker-machine ip consul):8500" \
                --virtualbox-disk-size "12000" --virtualbox-memory "2048" \
                --engine-opt="cluster-advertise=eth1:2376" swarm-node-0$i