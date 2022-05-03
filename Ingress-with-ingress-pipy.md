## Install KIND:
Please refer to doc [Installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) to install KIND first.

## Create a Kubernetes Cluster by KIND:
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
```shell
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

Please refer to [Download and install the OSM command-line tool](https://release-v1-1.docs.openservicemesh.io/docs/getting_started/setup_osm/#download-and-install-the-osm-command-line-tool)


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

## Install ingress-pipy:
```shell
kubectl apply -f https://github.com/flomesh-io/traffic-guru/releases/download/v0.1.1-beta2/traffic-guru.yaml
```

The output is like below:
```shell
kubectl apply -f https://github.com/flomesh-io/traffic-guru/releases/download/v0.1.1-beta2/traffic-guru.yaml
namespace/flomesh created
customresourcedefinition.apiextensions.k8s.io/clusters.flomesh.io created
customresourcedefinition.apiextensions.k8s.io/proxyprofiles.flomesh.io created
serviceaccount/traffic-guru created
role.rbac.authorization.k8s.io/traffic-guru-leader-election-role created
clusterrole.rbac.authorization.k8s.io/traffic-guru-role created
rolebinding.rbac.authorization.k8s.io/traffic-guru-leader-election-rolebinding created
clusterrolebinding.rbac.authorization.k8s.io/traffic-guru-rolebinding created
configmap/bootstrap-config created
configmap/connector-config created
configmap/jobs-config created
configmap/manager-config created
configmap/mesh-config created
configmap/repo-init-scripts created
service/ingress-pipy-controller created
service/repo-service created
service/service-aggregator created
service/webhook-service created
deployment.apps/bootstrap created
deployment.apps/ingress-pipy-controller created
deployment.apps/operator-manager created
deployment.apps/repo created
job.batch/install-default-components created
ingress.networking.k8s.io/ingress-repo created
ingressclass.networking.k8s.io/pipy created
mutatingwebhookconfiguration.admissionregistration.k8s.io/flomesh-mutating-webhook-configuration created
validatingwebhookconfiguration.admissionregistration.k8s.io/flomesh-validating-webhook-configuration created
```

Waiting for the ingress-pipy-controller is up and running:
```shell
kubectl wait --namespace flomesh \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/instance=ingress-pipy \
  --timeout=600s
```

After it's up, you'll see:
```shell
❯ kubectl wait --namespace flomesh \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/instance=ingress-pipy \
  --timeout=600s
pod/ingress-pipy-controller-79d5fc6fdb-xl99v condition met
```

Apply kind specific patches to forward the hostPorts to the ingress controller, and schedule it to the custom labeled node.
```shell
kubectl patch deployment -n flomesh ingress-pipy-controller -p \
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
```shell
osm namespace add "$pipy_ingress_namespace" --mesh-name "$osm_mesh_name" --disable-sidecar-injection
Namespace [flomesh] successfully added to mesh [osm]
```

## Create Demo Service
```shell
❯ kubectl create ns pipy-echo
namespace/pipy-echo created

❯ osm namespace add pipy-echo
Namespace [pipy-echo] successfully added to mesh [osm]

❯ kubectl -n pipy-echo create deployment pipy-echo --image=flomesh/pipy:0.30.0-100-echo --port=8080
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
```shell
❯ curl -i "http://$pipy_ingress_host:$pipy_ingress_port/echo"
HTTP/1.1 200 OK
x-envoy-upstream-service-time: 0
date: Tue, 03 May 2022 05:02:44 GMT
server: envoy
content-length: 11
connection: keep-alive

Hi, there!
```