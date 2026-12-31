# Using KRO for Hugo and gateway in my clusters

Lots of help from AI

## Install KRO into cluster

Not sure why AI specifies a version, currently 0.10 but I left it off  

```
helm upgrade --install kro `
  oci://registry.k8s.io/kro/charts/kro `
  --namespace kro-system `
  --create-namespace 
  ```


## RGDs
### rgd\rgd-traefik-gateway.yaml
The schema for defining new gateway entries for https endpoints
```
  listeners:
    - name: immich-https
      hostname: photos.3756home.org
      certificate: immich-https
```
See ``traefik\gateway.yaml`` as an example

### rgd\rgd-hugosite.yaml  
This RGD simplifies deploying a hugo site by combining everything into an app.yaml and letting KRO do the work

This RGD **does not** create the namespace for the site, that's a manual process.  All sites go into the namespace ``websites`` for now.

```
apiVersion: kro.run/v1alpha1
kind: HugoSite
metadata:
  name: 
  namespace: 
spec:
  image: 
  hostname: 
  replicas: 
  redirectToHttps: true
```
redirectToHttps - this allows a site to have a 301 redirect httproute added to the https endpoint.  This will require that you update the ``traefik\gateway.yaml`` file with the correct endpoint.  


## Sites

### hugo\justneverlift.yaml  
The values for the hugo site of justneverlift.com

