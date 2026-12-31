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
### Hugo site
This RGD simplifies deploying a hugo site by combining everything into an app.yaml and letting KRO do the work

This RGD **does not** create the namespace for the site, that's a manual process.  

- rgd\rgd-hugosite.yaml  
Defines the schema for a hugo site (deployment, service, gateway, https redirect)
