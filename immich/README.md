# IMMICH photo Sharing
https://docs.immich.app/install/docker-compose



## Helm Chart
Following video from this repo... https://github.com/oskariheino/raspberrypi/immich

**Requires CloudnativePG installed**

### Create namespace
```
kubectl apply -f immich-namespace.yaml
```
### PVC
```
kubectl apply -f immich-pvc.yaml
```
### Cluster
```
kubectl apply -f immich-cluster.yaml
```
### Helm chart install
```
helm install --create-namespace --namespace immich immich oci://ghcr.io/immich-app/immich-charts/immich --version 0.14.0 -f immich-values.yaml
```
### HPA
```
kubectl apply -f immich-hpa-server.yaml
```
### Gateway route
(this assumes gateway is up and has the https route)

```
kubectl apply -f immich-httproute.yaml
```

## Upgrade

### 4.0.1
Upgrade is required since 3.x and 4.x don't talk on mobile / server

```
helm upgrade immich `
    oci://ghcr.io/immich-app/immich-charts/immich `
    --version 0.14.0 `
    --namespace immich `
    -f immich-values.yaml
```



## Migration / Import from immich-go.exe
https://github.com/simulot/immich-go/blob/main/docs/examples.md#server-migration


### Migration 

```
immich-go upload from-immich `
  --from-server=https://photos.3756home.org `
  --from-api-key=old-api-key `
  --server=http://pics.192.168.100.141.nip.io `
  --api-key=new-api-key `
  --concurrent-tasks=1
```