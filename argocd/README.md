# Installing ArgoCD for automation

## install
```
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## Applications
See justneverlift.com for example.  Uses the KRO setup I build earlier.