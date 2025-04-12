Following is some rough notes on how I setup AWX on Kind, with HTTPS

## Kind install

Install Kind for your chosen OS by referring to the [official Kind documentation](https://kind.sigs.k8s.io/docs/user/quick-start/) for more information.

- Typically you will need to install Docker first. As I'm running Ubuntu, I chose docker engine and added myself to the Linux docker group.
- Also install [kubectl](https://kubernetes.io/docs/reference/kubectl/)
- Create a working directory in your profile, i.e. /home/tenwiseman/AWX

> cd /home/tenwiseman/AWX

Use your own user account when completing the following, not root or sudo.

## Create the Kind Cluster

Create a file called kind.config
```
apiVersion: kind.x-k8s.io/v1alpha4
kind: Cluster
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    listenAddress: "0.0.0.0"
    protocol: tcp
  - containerPort: 443
    hostPort: 443
    listenAddress: "0.0.0.0"
    protocol: tcp
- role: worker
```
Then create a cluster using that config

> kind create cluster --config=kind.config

Set cluster context for kubectl

> kubectl cluster-info --context kind-kind

## NGINX install

Install NGINX Ingress Controller

> kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

Patch this deployment removing nodeSelector constraints. Without this, ingress-nginx-controller will stay stuck in pending

> kubectl -n ingress-nginx patch deployment ingress-nginx-controller \
  --type='json' \
  -p='[{"op": "remove", "path": "/spec/template/spec/nodeSelector"}]'

## AWX install

Set the namespace context

> kubectl config set-context --current --namespace=awx

From the web find the latest stable tag release for [awx-operator](https://github.com/ansible/awx-operator/releases).
Mine is [2.19.1](https://github.com/ansible/awx-operator/releases/tag/2.19.1)

Clone the repository and checkout this tag
```
git clone git@github.com:ansible/awx-operator.git
cd awx-operator
git tag
git checkout tags/<tag>

# For instance:
git checkout tags/2.19.1
```

## Deploy AWX

Create a file named kustomization.yaml

Include the following referring to the chosen tag:

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - github.com/ansible/awx-operator/config/default?ref=2.19.1

images:
  - name: quay.io/ansible/awx-operator
    newTag: 2.19.1

namespace: awx
```
Run the following to apply the yaml

> kubectl apply -k .

Check NGINX Ingress Controller is running

> kubectl get pods -A
>> ingress-nginx        ingress-nginx-controller-xxxxxxx          1/1     Running     0          26h

## Install certificate files for HTTPS

Generate .crt and .key files suitable for your HTTPS infrastructure. I use [smallstep step-ca](https://smallstep.com/docs/step-ca/) but you can use whatever you have.

Copy them into a new certs subfolder, then define a new secret

> kubectl create secret tls kube1-tls-secret \
 --cert=./certs/myhost.crt \
 --key=./certs/myhost.key -n awx

## AWX-Ingress Config

Create a file, awx-ingress.yaml, replacing hostname as appropriate.
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: awx-demo-ingress
  namespace: awx
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - kube1.mydomain
      secretName: kube1-tls-secret
  rules:
    - host: kube1.mydomain
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: awx-demo-service
                port:
                  number: 80 
```

Apply this

> kubectl apply -f awx-ingress.yaml

## AWX Config

Create a file, awx-cr.yaml, replacing hostname as appropriate.

```
---
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx-demo
spec:
  ingress_type: ingress
  ingress_tls_secret: kube1-tls-secret 
  hostname: kube1.mydomain
```

Apply this

> kubectl apply -f awx-cr.yaml






















```
kind delete cluster
kind create cluster --config=kind.config
kubectl cluster-info --context kind-kind
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl -n ingress-nginx patch deployment ingress-nginx-controller \
  --type='json' \
  -p='[{"op": "remove", "path": "/spec/template/spec/nodeSelector"}]'

kubectl config set-context --current --namespace=awx
kubectl apply -k .

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```


# kubectl get pods -A # should not be pending!

Now go somewhere and generate PEM bundled certificates and keys. Copy them into a
certs subdirectory.

```
kubectl create secret tls kube1-tls-secret \
 --cert=./certs/myhost.crt \
 --key=./certs/myhost.key -n awx

kubectl apply -f awx-ingress.yaml
kubectl apply -f awx-cr.yaml
```

