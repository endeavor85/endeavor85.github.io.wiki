## Kubernetes Cheatsheet

- Deployment manages a ReplicaSet
- ReplicaSet manages a Pod
- Pod is an abstraction of Container

https://kubernetes.io/docs/reference/kubectl/cheatsheet/

`kubectl create deployment NAME --image=image`

Open shell to running pod:

`kubectl exec -it POD_NAME -- bin/bash`

create/update a deployment

`kubectl apply -f config.yaml`

List all resources in a namespace:

`kubectl get all -n NAMESPACE_NAME`

Set default namespace for subsequent `kubectl` calls

`kubectl config set-context --current --namespace=MY_NAMESPACE`

### Kubernetes in Production

#### Name Based Virtual Hosting

i.e. using subdomain to route to appropriate service
(e.g. svc1.domain.com -> service 1 app, svc2.domain.com -> service 2 app, where service 1 and service 2 are running in the same cluster)

https://kubernetes.io/docs/concepts/services-networking/ingress/#name-based-virtual-hosting

#### TLS

https://kubernetes.io/docs/concepts/services-networking/ingress/#tls