# Installing ArgoCD for automation

## install
```
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Patch for http locally
```
kubectl -n argocd patch configmap argocd-cmd-params-cm --type merge -p '{"data":{"server.insecure":"true"}}'
kubectl -n argocd rollout restart deployment/argocd-server
kubectl -n argocd rollout status deployment/argocd-server
```

```
kubectl apply -f httproute.yaml
```

http://argo.192.168.100.140.nip.io



## Applications
See justneverlift.com for example.  Uses the KRO setup I build earlier.