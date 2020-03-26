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

Build the [fabric-chaincode-wasmrt](https://github.com/hyperledgendary/fabric-chaincode-wasmrt) Wasm chaincode image

```
docker build -t hyperledgendary/wasm-chaincode .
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

## Run Wasm chaincode

Create a `chaincode.env` file, making sure the CHAINCODE_ID matches the chaincode code package identifier from the install command

```
CHAINCODE_SERVER_ADDRESS=wasmcc.example.com:9999
CHAINCODE_ID=wasmftw:43666abd4ffab6fe9b395647790c5edaee0878265a9aef345a15e99473e7d174
CHAINCODE_WASM_FILE=/local/fabric_contract.wasm
```

Run the chaincode

```
docker run -it --rm -v ${PWD}:/local:ro --entrypoint=/go/bin/fabric-chaincode-wasmrt --name wasmcc.example.com --hostname wasmcc.example.com --env-file chaincode.env --network=small_fabricdev hyperledgendary/wasm-chaincode
```

## Approve and commit the Wasm chaincode

Approve the chaincode, making sure the CHAINCODE_ID matches the chaincode code package identifier from the install command

```
docker exec humboldt.cli peer lifecycle chaincode approveformyorg -o orderer.example.com:7050 --ordererTLSHostnameOverride orderer.example.com --tls true --cafile /etc/hyperledger/fabric/crypto-config/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --channelID smallchannel --name wasmftw --version 1 --sequence 1 --waitForEvent --package-id wasmftw:43666abd4ffab6fe9b395647790c5edaee0878265a9aef345a15e99473e7d174
```

Commit the chaincode

```
docker exec humboldt.cli peer lifecycle chaincode commit -o orderer.example.com:7050 --tls true --cafile /etc/hyperledger/fabric/crypto-config/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem --channelID smallchannel --name wasmftw --version 1 --sequence 1
```

## Run a transaction!

Good luck!

```
docker exec humboldt.cli peer chaincode invoke -o orderer.example.com:7050 --tls true --cafile /etc/hyperledger/fabric/crypto-config/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C smallchannel -n wasmftw -c '{"function":"create_asset","Args":["bond007"]}'
```

