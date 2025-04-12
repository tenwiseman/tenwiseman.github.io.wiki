Following is some rough notes on how I successfully setup AWX on Kind, with HTTPS on the web interface.

It's based on the [Ansible AWX Operator Documentation for AWX Operator on Kind](https://ansible.readthedocs.io/projects/awx-operator/en/latest/installation/kind-install.html)

> Disclaimer: This is all installable entirely at your own risk. Please create this on non-critical infrastructure that is not internet facing or running someone else's critical production. With regard to support, I can't be anywhere as helpful as ChatGPT. It's how I roll these days ...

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
Currently it's [2.19.1](https://github.com/ansible/awx-operator/releases/tag/2.19.1)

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

Copy them into a new certs subfolder, then define this as a secret

> kubectl create secret tls kube1-tls-secret \
 --cert=./certs/kube1.crt \
 --key=./certs/kube1.key -n awx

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

Apply this configuration with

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

Apply this configuration with

> kubectl apply -f awx-cr.yaml

After approximately five minutes, check all pods are running
- in particular you are looking for awx-demo-web-xxxxxxx

> kubectl get pods -A
>> NAMESPACE            NAME                                               READY   STATUS      RESTARTS   AGE \
awx                  awx-demo-migration-24.6.1-l7qbj                    0/1     Completed   0          27h \
awx                  awx-demo-postgres-15-0                             1/1     Running     0          27h \
awx                  awx-demo-task-5cdf56dbb6-6w8k2                     4/4     Running     0          27h \
awx                  awx-demo-web-975f776d-kjrk9                        3/3     Running     0          27h \
awx                  awx-operator-controller-manager-58b7c97f4b-cdhf4   2/2     Running     0          27h \
ingress-nginx        ingress-nginx-admission-create-kfnr8               0/1     Completed   0          27h \
ingress-nginx        ingress-nginx-admission-patch-8s5m5                0/1     Completed   1          27h \
ingress-nginx        ingress-nginx-controller-5f7cc96799-bqdps          1/1     Running     0          27h \
kube-system          coredns-668d6bf9bc-h6psf                           1/1     Running     0          27h \
kube-system          coredns-668d6bf9bc-qc7bc                           1/1     Running     0          27h \
kube-system          etcd-kind-control-plane                            1/1     Running     0          27h \
kube-system          kindnet-ggmnl                                      1/1     Running     0          27h \
kube-system          kindnet-zc8vx                                      1/1     Running     0          27h \
kube-system          kube-apiserver-kind-control-plane                  1/1     Running     0          27h \
kube-system          kube-controller-manager-kind-control-plane         1/1     Running     0          27h \
kube-system          kube-proxy-66fkw                                   1/1     Running     0          27h \
kube-system          kube-proxy-bqf4p                                   1/1     Running     0          27h \
kube-system          kube-scheduler-kind-control-plane                  1/1     Running     0          27h \
local-path-storage   local-path-provisioner-7dc846544d-6rmqn            1/1     Running     0          27h

Also, you can look at the operator pod logs in order to know where the installation process is at:

> kubectl logs -f deployments/awx-operator-controller-manager -c awx-manager


## Testing the AWX website

Testing locally, you should get back some HTML from this command.
> curl -vk https://kube1.domain

- If you don't, then why not ask my mate, ChatGPT. He knows everything about the errors. 

If you are successful, then https://kube1.domain should work from a network web browser.
It may take a while displaying 'AWX Upgrading' until you get to the login page.

By default, the admin user is admin and the password is available in the awx-demo-admin-password secret.

To retrieve the admin password, run:

> kubectl get secret awx-demo-admin-password -o jsonpath="{.data.password}" | base64 --decode ; echo
>> yDL2Cx5Za94g9MvBP6B73nzVLlmfgPjR


## Rip it up and start again ...

The following 'recreatepods' bash script, will repeat the above minus creating the configuration files

```bash
#!/bin/bash
kind delete cluster
kind create cluster --config=kind.config
kubectl cluster-info --context kind-kind
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl -n ingress-nginx patch deployment ingress-nginx-controller \
  --type='json' \
  -p='[{"op": "remove", "path": "/spec/template/spec/nodeSelector"}]'
kubectl config set-context --current --namespace=awx
kubectl apply -k .

echo "waiting for controller to be ready"

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s

kubectl create secret tls kube1-tls-secret \
 --cert=./certs/kube1.crt \
 --key=./certs/kube1.key -n awx

kubectl apply -f awx-ingress.yaml
kubectl apply -f awx-cr.yaml

echo "please wait for web app"
```
You probably now have a great Scottish pop song by Orange Juice dancing around your head. Drop this and fire up Spotify!