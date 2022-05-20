## Prerequisites

- Kubernetes 1.19+
- [kind](https://kind.sigs.k8s.io)

## Install kind:
Please refer to kind's [documentation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) to install [kind](https://kind.sigs.k8s.io) first.

## Create a Kubernetes Cluster by **kind**:
```shell
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: ingress-pipy
nodes:
- role: control-plane
  image: kindest/node:v1.21.10
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
EOF
```

You'll see the output like this:
```console
Creating cluster "ingress-pipy" ...
 ✓ Ensuring node image (kindest/node:v1.21.10) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-ingress-pipy"
You can now use your cluster with:

kubectl cluster-info --context kind-ingress-pipy

Have a nice day! 👋

```

## Install OSM CLI:

Please refer to [Download and install the OSM command-line tool](https://release-v1-1.docs.openservicemesh.io/docs/getting_started/setup_osm/#download-and-install-the-osm-command-line-tool).


## Install OSM to kubernetes cluster:
```shell
export osm_namespace=osm-system 
export osm_mesh_name=osm 

osm install --mesh-name "$osm_mesh_name" --osm-namespace "$osm_namespace"
```

You'll see the output like this:
```shell
OSM installed successfully in namespace [osm-system] with mesh name [osm]
```

## Install [FSM](https://github.com/flomesh-io/fsm):

[Helm](https://helm.sh) must be installed to use the charts.
Please refer to Helm's [documentation](https://helm.sh/docs/) to get started.


Once Helm is set up properly, add the repo as follows:

```console
helm repo add fsm https://flomesh-io.github.io/fsm
```

Then you're good to install FSM:

```console
helm install fsm fsm/fsm --namespace flomesh --create-namespace
```

The output is like below:
```console
❯ helm install fsm fsm/fsm --namespace flomesh --create-namespace
NAME: fsm
LAST DEPLOYED: Fri May 20 13:49:11 2022
NAMESPACE: flomesh
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
Congratulations! The fsm control plane has been installed in your Kubernetes cluster!
```

Waiting for the ingress-pipy-controller is up and running:
```shell
kubectl wait --namespace flomesh \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/instance=ingress-pipy \
  --timeout=600s
```

After it's up, you'll see:
```console
❯ kubectl wait --namespace flomesh \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/instance=ingress-pipy \
  --timeout=600s
pod/ingress-pipy-84db669d4d-c96nc condition met
```

Apply kind specific patches to forward the hostPorts to the ingress controller, and schedule it to the custom labeled node.
```shell
kubectl patch deployment -n flomesh ingress-pipy -p \
'{
  "spec": {
    "template": {
      "spec": {
        "containers": [
          {
            "name": "ingress",
            "ports": [
              {
                "containerPort": 8000,
                "hostPort": 80,
                "name": "ingress",
                "protocol": "TCP"
              }
            ]
          }
        ],
        "nodeSelector": {
          "ingress-ready": "true"
        }
      }
    }
  }
}'

```

Apply kind specific patch to change service type to NodePort:
```shell
kubectl patch service -n flomesh ingress-pipy-controller -p '{"spec":{"type":"NodePort"}}'
```

Export env and add the ingress-pipy namespace to osm:
```shell
export pipy_ingress_namespace=flomesh
export pipy_ingress_service=ingress-pipy-controller
export pipy_ingress_host="127.0.0.1"
export pipy_ingress_port="$(kubectl -n "$pipy_ingress_namespace" get service "$pipy_ingress_service" -o jsonpath='{.spec.ports[?(@.name=="http")].port}')"

osm namespace add "$pipy_ingress_namespace" --mesh-name "$osm_mesh_name" --disable-sidecar-injection
```

You'll see:
```console
osm namespace add "$pipy_ingress_namespace" --mesh-name "$osm_mesh_name" --disable-sidecar-injection
Namespace [flomesh] successfully added to mesh [osm]
```

## Create Demo Service
```shell
❯ kubectl create ns pipy-echo
namespace/pipy-echo created

❯ osm namespace add pipy-echo
Namespace [pipy-echo] successfully added to mesh [osm]

❯ kubectl -n pipy-echo create deployment pipy-echo --image=flomesh/pipy:0.30.0-158-echo --port=8080
deployment.apps/pipy-echo created

❯ kubectl -n pipy-echo create service clusterip pipy-echo --tcp=8080:8080
service/pipy-echo created
```

## HTTP Ingress
Next, we will create the Ingress and IngressBackend configurations necessary to allow external clients to access the pipy-echo service on port 8080 in the pipy-echo namespace. The connection from the ingress-pipy service to the pipy-echo backend pod will be unencrypted since we aren’t using TLS.

```shell
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: pipy-echo
  namespace: pipy-echo
spec:
  ingressClassName: pipy
  rules:
  - http:
      paths:
      - path: /echo
        pathType: Prefix
        backend:
          service:
            name: pipy-echo
            port:
              number: 8080
---
kind: IngressBackend
apiVersion: policy.openservicemesh.io/v1alpha1
metadata:
  name: pipy-echo
  namespace: pipy-echo
spec:
  backends:
  - name: pipy-echo
    port:
      number: 8080 
      protocol: http
  sources:
  - kind: Service
    namespace: "$pipy_ingress_namespace"
    name: "$pipy_ingress_service"
EOF
```

Now, we expect external clients to be able to access the pipy-echo service for HTTP requests:
```console
❯ curl -i "http://$pipy_ingress_host:$pipy_ingress_port/echo"
HTTP/1.1 200 OK
x-envoy-upstream-service-time: 0
date: Fri, 20 May 2022 05:57:04 GMT
server: envoy
content-length: 11
connection: keep-alive

Hi, there!
```