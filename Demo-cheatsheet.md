These commands _should_ show the Wasm chaincode working with the small network from [fabric-dev-networks](https://github.com/hyperledgendary/fabric-dev-networks)...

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
```