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
helm install immich `
    oci://ghcr.io/immich-app/immich-charts/immich `
    --version 0.14.0 `
    --namespace immich `
    -f immich-values.yaml```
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

## Migration to new cluster / PV
The old and new clusters both have access to the same NFS server, but different paths.

This will document the pices for migration to the new cluster 
- Old Cluster = Talos 
- New Cluster = K3s

The NFS share is on the laptop (192.168.100.50):
- ``/mnt/juicefs/talos``
- ``/mnt/juicefs/laptop``

### Create ``immich-library-pv.yaml``
This is the path to the original PV that the old cluster had

```
kubectl get pvc -n immich immich-library-pvc -o yaml | Select-String "volumeName"
```

```
kubectl get pv pvc-37da34c8-6d95-4c06-904d-953ee0bae088 -o yaml > immich-library-pv.yaml
```

Modify the immich-library-pv.yaml to be "clean" for the PVC to use

The rest of the install can continue at cluster creation.


**Other PG changes i have to document**