Using [Pipy](https://github.com/flomesh-io/pipy) as **osm** data plane, E2E test cases status as below:

Download [Excel report](report/test.e2e.xlsx)

| No   | Context                                                      | ARM64  | AMD64  |
| ---- | ------------------------------------------------------------ | ------------ | ------------ |
| 01   | CertManagerSimpleClientServer                                | :white_check_mark:       | :white_check_mark:       |
| 02   | SimpleClientServer  traffic test involving osm-controller restart: HTTP | :white_check_mark:       | :white_check_mark:       |
| 03   | DebugServer                                                  | :white_check_mark:       | :white_check_mark:       |
| 04   | DeploymentsClientServer                                      | :white_check_mark:       | :white_check_mark:       |
| 05   | HTTP egress policy  without route matches                    | :white_check_mark:       | :white_check_mark:       |
| 06   | HTTP egress policy  with route match                         | :white_check_mark:       | :white_check_mark:       |
| 07   | HTTPS egress policy                                          | :white_check_mark:       | :white_check_mark:       |
| 08   | TCP egress policy                                            | :white_check_mark:       | :white_check_mark:       |
| 09   | Egress                                                       | :white_check_mark:       | :white_check_mark:       |
| 10   | Fluent Bit deployment                                        | :white_check_mark:       | :white_check_mark:       |
| 11   | Fluent Bit output                                            | :white_check_mark:       | :white_check_mark:       |
| 12   | Garbage Collection                                           | :white_check_mark:       | :white_check_mark:       |
| 13   | gRPC insecure traffic  origination over HTTP2 with SMI HTTP routes | :white_check_mark:         | :white_check_mark:         |
| 14   | gRPC secure traffic  origination over HTTP2 with SMI TCP routes | :white_check_mark:         | :white_check_mark:         |
| 15   | HashivaultSimpleClientServer                                 | :white_check_mark:       | :white_check_mark:       |
| 16   | Test health probes can succeed                               | :white_check_mark:       | :white_check_mark:       |
| 17   | Helm install using  default values                           | :white_check_mark:       | :white_check_mark:       |
| 18   | Ignore Label                                                 | :white_check_mark:       | :white_check_mark:       |
| 19   | HTTP ingress with  IngressBackend                            | :white_check_mark:       | :white_check_mark:       |
| 20   | When OSM is Installed                                        | :white_check_mark:       | :white_check_mark:       |
| 21   | Test IP range  exclusion                                     | :white_check_mark:       | :white_check_mark:       |
| 22   | Version v1.22.8                                              | :white_check_mark:       | :white_check_mark:       |
| 23   | Version v1.21.11                                             | :white_check_mark:       | :white_check_mark:       |
| 24   | Custom WASM metrics  between one client pod and one server   | Skip*         | Skip         |
| 25   | Multiple service  ports                                      | :white_check_mark:       | :white_check_mark:       |
| 26   | Multiple services  matching same pod                         | :white_check_mark:       | :white_check_mark:       |
| 27   | Becomes ready after  being reinstalled                       | :white_check_mark:       | :white_check_mark:       |
| 28   | PermissiveToSmiSwitching                                     | :white_check_mark:       | :white_check_mark:       |
| 29   | Permissive mode HTTP  test with a Kubernetes Service for the Source | :white_check_mark:       | :white_check_mark:       |
| 30   | Permissive mode HTTP  test without a Kubernetes Service for the Source | :white_check_mark:       | :white_check_mark:       |
| 31   | Test traffic flowing  from client to server with a Kubernetes Service for the Source: HTTP | :white_check_mark:       | :white_check_mark:       |
| 32   | Test traffic flowing  from client to server without a Kubernetes Service for the Source: HTTP | :white_check_mark:       | :white_check_mark:       |
| 33   | Test global port  exclusion                                  | :white_check_mark:       | :white_check_mark:       |
| 34   | Test pod level port  exclusion                               | :white_check_mark:       | :white_check_mark:       |
| 35   | proxy resources                                              | :white_check_mark:       | :white_check_mark:       |
| 36   | Enable Reconciler                                            | :white_check_mark:       | :white_check_mark:       |
| 37   | SMI TrafficTarget is  set up properly                        | :white_check_mark:       | :white_check_mark:       |
| 38   | SMI Traffic Target is  not in the same namespace as the destination | :white_check_mark:       | :white_check_mark:       |
| 39   | SimpleClientServer  TCP with SMI policies                    | :white_check_mark:       | :white_check_mark:       |
| 40   | SimpleClientServer  TCP in permissive mode                   | :white_check_mark:       | :white_check_mark:       |
| 41   | SimpleClientServer  egress TCP                               | :white_check_mark:       | :white_check_mark:       |
| 42   | TCP server-first traffic                                     | :white_check_mark:       | :white_check_mark:       |
| 43   | HTTP recursive  traffic splitting with SMI                   | :white_check_mark:       | :white_check_mark:       |
| 44   | TCP recursive traffic  splitting with SMI                    | :white_check_mark:       | :white_check_mark:       |
| 45   | ClientServerTrafficSplitSameSA                               | :white_check_mark:       | :white_check_mark:       |
| 46   | HTTP traffic  splitting - root service selector matches backends | :white_check_mark:       | :white_check_mark:       |
| 47   | HTTP traffic  splitting with SMI                             | :white_check_mark:       | :white_check_mark:       |
| 48   | TCP traffic splitting  with SMI                              | :white_check_mark:       | :white_check_mark:       |
| 49   | HTTP traffic  splitting with Permissive mode                 | :white_check_mark:       | :white_check_mark:       |
| 50   | Tests upgrading the  control plane                           | Skip         | Skip         |
| 51   | With SMI Traffic  Target validation enabled                  | :white_check_mark:       | :white_check_mark:       |
| 52   | With SMI validation  disabled                                | :white_check_mark:       | :white_check_mark:       |

### Skip list

* Pipy doesn't support **WASM** extension


### How to run

Follow [e2e guide](https://github.com/flomesh-io/osm/blob/main/tests/e2e/README.md) for executing e2e testcases.
