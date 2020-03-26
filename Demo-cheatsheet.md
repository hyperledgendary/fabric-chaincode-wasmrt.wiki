These commands _should_ show the Wasm chaincode working with the small network from [fabric-dev-networks](https://github.com/hyperledgendary/fabric-dev-networks)...

## Build docker images

Download the Hyperledger Fabric docker images

```
curl -sSL https://raw.githubusercontent.com/hyperledger/fabric/master/scripts/bootstrap.sh | bash -s -- 2.0.0-beta 1.4.4 0.4.18 -s -b
```

Build the [fabric-builders](https://github.com/hyperledgendary/fabric-builders) builder peer image

```
docker build -t hyperledgendary/fabric-builder-peer .
```

Build the [fabric-dev-networks](https://github.com/hyperledgendary/fabric-dev-networks) custom tools image

```
docker build -t hyperledgendary/fabric-tools .
```

## Create Fabric network

Generate the small network config files

```
docker run --rm -v small_config:/etc/hyperledger/fabric -w /etc/hyperledger/fabric --entrypoint=/bin/bash hyperledgendary/fabric-tools -c "setnet.sh"
```

Replace `core.yaml` file with one from [fabric-builders](https://github.com/hyperledgendary/fabric-builders)

```
docker run --rm -v ${PWD}:/local:ro -v small_config:/etc/hyperledger/fabric -w /etc/hyperledger/fabric --entrypoint=/bin/bash hyperledgendary/fabric-tools -c "cp /local/core.yaml ."
```

Update the small network `docker-compose.yaml` file to use `hyperledgendary/fabric-builder-peer` images

```
sed -i.bak 's|hyperledger/fabric-peer|hyperledgendary/fabric-builder-peer|g' docker-compose.yaml
```

Bring up the docker compose network

```
docker-compose -f docker-compose.yaml up -d orderer.example.com peer0.humboldt.example.com couchdb cli
```

Create the Fabric network

```
docker exec humboldt.cli mknet.sh
```

## Package and install Wasm chaincode

Create a `connection.json` file with details of how Fabric will connect to the external service chaincode

```
{
  "address": "wasmcc.example.com:9999",
  "dial_timeout": "10s",
  "tls_required": false
}
```

Package the `connection.json` file using the [pkgcc.sh](https://github.com/hyperledgendary/fabric-builders/blob/master/tools/pkgcc.sh) script

```
pkgcc.sh -l wasmftw -t external connection.json
```

Copy the chaincode package to a docker volume for installing

```
docker run --rm -v ${PWD}:/local:ro -v small_cli:/var/hyperledgendary/fdn -w /var/hyperledgendary/fdn --entrypoint=/bin/bash hyperledgendary/fabric-tools -c "cp /local/wasmftw.tgz ."
```

Install the new chaincode package

```
docker exec humboldt.cli peer lifecycle chaincode install /var/hyperledgendary/fdn/wasmftw.tgz
```