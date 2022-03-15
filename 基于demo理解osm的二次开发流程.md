

# 基于demo理解osm的二次开发流程

通过本文档，尝试让开发人员快速掌握OpenServiceMesh二次开发的流程。

建议优选阅读 [demo/readme.md](https://github.com/flomesh-io/osm/tree/main/demo#readme)

## 1.准备工作

### 1.1获取工程源码

**下载OpenServiceMesh源码，切换到v1.0.0，获取go依赖库**

```
git clone https://github.com/openservicemesh/osm.git
cd osm
git checkout v1.0.0
git status
GO111MODULE=on GOPROXY=https://goproxy.cn go get -d ./...
```

### 1.2环境设置

**通过环境变量，设置使用本地的Registry**

```
echo export CTR_REGISTRY=localhost:5000/flomesh >> ~/.bashrc
source ~/.bashrc
```

**初始化.env，调整超时时间**

```
make .env
sed -i 's/# export TIMEOUT=90s/export TIMEOUT=900s/g' .env
```

### 1.3支持远程调试模式

#### 1.3.1注入远程调试工具dlv

```
sed -i '/WORKDIR \/osm/i\WORKDIR /delve' dockerfiles/Dockerfile.osm-bootstrap
sed -i '/WORKDIR \/osm/i\RUN --mount=type=cache,target=/root/.cache/go-build \\' dockerfiles/Dockerfile.osm-bootstrap
sed -i '/WORKDIR \/osm/i\    --mount=type=cache,target=/go/pkg \\' dockerfiles/Dockerfile.osm-bootstrap
sed -i '/WORKDIR \/osm/i\    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go install github.com/go-delve/delve/cmd/dlv@latest' dockerfiles/Dockerfile.osm-bootstrap
sed -i '/COPY --from=builder/a\COPY --from=builder /go/bin/dlv /' dockerfiles/Dockerfile.osm-bootstrap

sed -i '/WORKDIR \/osm/i\WORKDIR /delve' dockerfiles/Dockerfile.osm-injector
sed -i '/WORKDIR \/osm/i\RUN --mount=type=cache,target=/root/.cache/go-build \\' dockerfiles/Dockerfile.osm-injector
sed -i '/WORKDIR \/osm/i\    --mount=type=cache,target=/go/pkg \\' dockerfiles/Dockerfile.osm-injector
sed -i '/WORKDIR \/osm/i\    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go install github.com/go-delve/delve/cmd/dlv@latest' dockerfiles/Dockerfile.osm-injector
sed -i '/COPY --from=builder/a\COPY --from=builder /go/bin/dlv /' dockerfiles/Dockerfile.osm-injector

sed -i '/WORKDIR \/osm/i\WORKDIR /delve' dockerfiles/Dockerfile.osm-controller
sed -i '/WORKDIR \/osm/i\RUN --mount=type=cache,target=/root/.cache/go-build \\' dockerfiles/Dockerfile.osm-controller
sed -i '/WORKDIR \/osm/i\    --mount=type=cache,target=/go/pkg \\' dockerfiles/Dockerfile.osm-controller
sed -i '/WORKDIR \/osm/i\    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go install github.com/go-delve/delve/cmd/dlv@latest' dockerfiles/Dockerfile.osm-controller
sed -i '/COPY --from=builder/a\COPY --from=builder /go/bin/dlv /' dockerfiles/Dockerfile.osm-controller
```

#### 1.3.2增加GCC编译参数，支持GDB变量打印

```
sed -i 's/-ldflags "$LDFLAGS"/-ldflags "$LDFLAGS" -gcflags=all="-N -l"/g' dockerfiles/Dockerfile.osm-bootstrap
sed -i 's/-ldflags "$LDFLAGS"/-ldflags "$LDFLAGS" -gcflags=all="-N -l"/g' dockerfiles/Dockerfile.osm-injector
sed -i 's/-ldflags "$LDFLAGS"/-ldflags "$LDFLAGS" -gcflags=all="-N -l"/g' dockerfiles/Dockerfile.osm-controller
```

#### 1.3.3删除Makefile中GCC优化编译参数

```
sed -i 's/ -s -w"/"/g' Makefile
```

#### 1.3.4设置远程调试端口号

```
sed -i '/containerPort: 9091/a\              containerPort: 30121' charts/osm/templates/osm-bootstrap-deployment.yaml
sed -i '/containerPort: 9091/a\            - name: "dlv"' charts/osm/templates/osm-bootstrap-deployment.yaml
sed -i "s#command: \['/osm-bootstrap'\]#command: \['/dlv', '--listen=:30121', '--headless=true', '--api-version=2', '--accept-multiclient', 'exec', '/osm-bootstrap', '--continue', '--'\]#g" charts/osm/templates/osm-bootstrap-deployment.yaml

sed -i '/containerPort: 9091/a\              containerPort: 30123' charts/osm/templates/osm-deployment.yaml
sed -i '/containerPort: 9091/a\            - name: "dlv"' charts/osm/templates/osm-deployment.yaml
sed -i "s#command: \['/osm-controller'\]#command: \['/dlv', '--listen=:30123', '--headless=true', '--api-version=2', '--accept-multiclient', 'exec', '/osm-controller', '--continue', '--'\]#g" charts/osm/templates/osm-deployment.yaml

sed -i '/containerPort: 9091/a\              containerPort: 30122' charts/osm/templates/osm-injector-deployment.yaml
sed -i '/containerPort: 9091/a\            - name: "dlv"' charts/osm/templates/osm-injector-deployment.yaml
sed -i "s#command: \['/osm-injector'\]#command: \['/dlv', '--listen=:30122', '--headless=true', '--api-version=2', '--accept-multiclient', 'exec', '/osm-injector', '--continue', '--'\]#g" charts/osm/templates/osm-injector-deployment.yaml
```

#### 1.3.5远程调试会增加内存的使用，放大内存上限

```
sed -i 's/memory: "64M"/memory: "256M"/g' charts/osm/values.yaml
sed -i 's/memory: "128M"/memory: "256M"/g' charts/osm/values.yaml
```

### 1.4GOPROXY国内代理

```
sed -i 's/CH go/CH GO111MODULE=on GOPROXY=https:\/\/goproxy.cn go/g' dockerfiles/Dockerfile.demo
sed -i 's/CH go/CH GO111MODULE=on GOPROXY=https:\/\/goproxy.cn go/g' dockerfiles/Dockerfile.osm-bootstrap
sed -i 's/CH go/CH GO111MODULE=on GOPROXY=https:\/\/goproxy.cn go/g' dockerfiles/Dockerfile.osm-injector
sed -i 's/CH go/CH GO111MODULE=on GOPROXY=https:\/\/goproxy.cn go/g' dockerfiles/Dockerfile.osm-controller
```

### 1.5丰富image里常用的操作指令

```
sed -i 's#gcr.io/distroless/base#--platform=$BUILDPLATFORM busybox:1.33#g' dockerfiles/Dockerfile.demo
sed -i 's#gcr.io/distroless/static#--platform=$BUILDPLATFORM busybox:1.33#g' dockerfiles/Dockerfile.osm-bootstrap
sed -i 's#gcr.io/distroless/static#--platform=$BUILDPLATFORM busybox:1.33#g' dockerfiles/Dockerfile.osm-injector
sed -i 's#gcr.io/distroless/static#--platform=$BUILDPLATFORM busybox:1.33#g' dockerfiles/Dockerfile.osm-controller
```

## 2.清理images

### 2.1清理本地Registry上的images

**获取本地Registry容器ID:**

```
docker ps --filter 'name=kind-registry' | awk -F ' ' '{print $1}'
#CONTAINER
#4370702d476c
```

**清理本地Registry上的镜像**

```
docker exec 4370702d476c  bin/registry garbage-collect /etc/docker/registry/config.yml
docker exec 4370702d476c rm -rf /var/lib/registry/docker/registry/v2/repositories
docker restart 4370702d476c
```

**查看本地Registry上的镜像**

```
curl http://localhost:5000/v2/_catalog
```

### 2.2清理本地镜像

```
docker ps -a | grep osm- | awk -F' ' '{print $1}' | xargs docker stop
docker ps -a | grep osm- | awk -F' ' '{print $1}' | xargs docker rm
docker images -a|grep localhost:5000 | awk -F ' ' '{print $1}' | xargs docker rmi
```

## 3.工程发布

完成相关的功能代码修改后，执行如下操作

### 3.1编译image文件

```
make docker-build DOCKER_BUILDX_OUTPUT=type=docker
```

### 3.2上传image文件

```
docker push localhost:5000/flomesh/osm-bootstrap
docker push localhost:5000/flomesh/osm-injector
docker push localhost:5000/flomesh/osm-controller
docker push localhost:5000/flomesh/tcp-client
docker push localhost:5000/flomesh/tcp-echo-server
docker push localhost:5000/flomesh/bookwarehouse
docker push localhost:5000/flomesh/bookstore
docker push localhost:5000/flomesh/bookthief
docker push localhost:5000/flomesh/bookbuyer
docker push localhost:5000/flomesh/osm-crds
docker push localhost:5000/flomesh/init
```

### 3.3更新values.yaml文件中image digest

```
sed -i "s/osmController: \".*\"/osmController: \"`make docker-digest-osm-controller | awk -F' ' '{print $2}'`\"/g" charts/osm/values.yaml
sed -i "s/osmInjector: \".*\"/osmInjector: \"`make docker-digest-osm-injector | awk -F' ' '{print $2}'`\"/g" charts/osm/values.yaml
sed -i "s/osmSidecarInit: \".*\"/osmSidecarInit: \"`make docker-digest-init | awk -F' ' '{print $2}'`\"/g" charts/osm/values.yaml
sed -i "s/osmCRDs: \".*\"/osmCRDs: \"`make docker-digest-osm-crds | awk -F' ' '{print $2}'`\"/g" charts/osm/values.yaml
sed -i "s/osmBootstrap: \".*\"/osmBootstrap: \"`make docker-digest-osm-bootstrap | awk -F' ' '{print $2}'`\"/g" charts/osm/values.yaml
```

### 3.4编译osm

```
rm -rf bin/osm
rm -rf cmd/cli/chart.tgz
make build-osm
```

### 3.5启动kind集群

```
make kind-reset
make kind-up
```

### 3.6设置secret

#### 3.6.1创建secret

**只需执行一次，后续再发布时，本步骤可忽略**

```
kubectl create namespace osm-system

kubectl --namespace=osm-system \
create secret docker-registry acr-creds \
--docker-server=localhost:5000 \
--docker-username=flomesh \
--docker-password=flomesh

kubectl get secret acr-creds --namespace=osm-system
```

#### 3.6.2设置.env文件secret

```
sed -i '/export CTR_REGISTRY_PASSWORD=/i\export CTR_REGISTRY_USERNAME=flomesh' .env
sed -i 's/^export CTR_REGISTRY_PASSWORD=.*/export CTR_REGISTRY_PASSWORD=flomesh/' .env
```

### 3.7开启一个窗口监视pods的状态

```
watch -n 2 kubectl get pods -A -o wide
```

### 3.8运行demo

```
./demo/run-osm-demo.sh
```

### 3.9打开调试端口转发

```
kubectl port-forward osm-bootstrap-579797c66b-7qrtq 30121:30121 -n osm-system &
kubectl port-forward osm-injector-987844454-pb77f 30122:30122 -n osm-system &
kubectl port-forward osm-controller-66d5966dc9-nl9h2 30123:30123 -n osm-system &
```

### 3.10 IDE里配置远程调试并运行

### 3.11调整流量策略并运行

```
demo/deploy-traffic-specs.sh
demo/deploy-traffic-split.sh
demo/deploy-traffic-target.sh
demo/deploy-traffic-target-with-same-sa.sh
```

**Enjoy it!**