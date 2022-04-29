
OSM scripts require changes for it to run on ARM64 platform. This wiki details steps required to setup OSM environment on ARM64 platform. Below steps assume you are running a ARM64 linux based environment.

# Steps Required

1. Setup `OSM_HOME` environment variable to point it to `osm` directory. This should be directory where you have cloned the `osm` code base.
2. Run below shell script to perform the changes to required files

```sh
    find ${OSM_HOME}/charts -type f | xargs sed -i 's/amd64/arm64/g'
    find ${OSM_HOME}/demo -type f | xargs sed -i 's/amd64/arm64/g'
    sed -i 's/kind create cluster --name/kind create cluster --image kindest\/node-arm64:v1.20.15 --name/g' ${OSM_HOME}/scripts/kind-with-registry.sh
    sed -i 's/image: mysql:5.6/image: devilbox\/mysql:mysql-8.0/g' ${OSM_HOME}/demo/deploy-mysql.sh
    sed -i 's/repository: envoyproxy\/envoy-alpine/repository: envoyproxy\/envoy/g' ${OSM_HOME}/charts/osm/values.yaml
    sed -i 's/envoy-alpine@sha256:6502a637c6c5fba4d03d0672d878d12da4bcc7a0d0fb3f1d506982dde0039abd/envoy@sha256:9bbd3140c7ba67e32ecdf1731c03f010e2de386ef84d215023327624fc2c37ae/g' ${OSM_HOME}/charts/osm/values.yaml
    sed -i 's/envoy-alpine@sha256:6502a637c6c5fba4d03d0672d878d12da4bcc7a0d0fb3f1d506982dde0039abd/envoy@sha256:9bbd3140c7ba67e32ecdf1731c03f010e2de386ef84d215023327624fc2c37ae/g' ${OSM_HOME}/charts/osm/values.schema.json
```

## One-step shell script 

You can use below shell script to pass `OSM_HOME` and `BUILD_ARCH` parameters to perform the same changes.

```sh
#!/bin/bash

set -euo pipefail

if [ -z "$1" ]; then
  echo "Error: expected one argument OSM_HOME"
  exit 1
fi

if [ -z "$2" ]; then
  echo "Error: expected one argument OS_ARCH"
  exit 1
fi

OSM_HOME=$1
BUILD_ARCH=$2

if [[ "${BUILD_ARCH}" == "arm64" ]]; then
  find ${OSM_HOME}/charts -type f | xargs sed -i 's/amd64/arm64/g'
  find ${OSM_HOME}/demo -type f | xargs sed -i 's/amd64/arm64/g'
  sed -i 's/kind create cluster --name/kind create cluster --image kindest\/node-arm64:v1.20.15 --name/g' ${OSM_HOME}/scripts/kind-with-registry.sh
  sed -i 's/image: mysql:5.6/image: devilbox\/mysql:mysql-8.0/g' ${OSM_HOME}/demo/deploy-mysql.sh
  sed -i 's/repository: envoyproxy\/envoy-alpine/repository: envoyproxy\/envoy/g' ${OSM_HOME}/charts/osm/values.yaml
  sed -i 's/envoy-alpine@sha256:6502a637c6c5fba4d03d0672d878d12da4bcc7a0d0fb3f1d506982dde0039abd/envoy@sha256:9bbd3140c7ba67e32ecdf1731c03f010e2de386ef84d215023327624fc2c37ae/g' ${OSM_HOME}/charts/osm/values.yaml
  sed -i 's/envoy-alpine@sha256:6502a637c6c5fba4d03d0672d878d12da4bcc7a0d0fb3f1d506982dde0039abd/envoy@sha256:9bbd3140c7ba67e32ecdf1731c03f010e2de386ef84d215023327624fc2c37ae/g' ${OSM_HOME}/charts/osm/values.schema.json
fi
```