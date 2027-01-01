# Setting up Minecraft on my Talos Cluster

https://github.com/itzg/minecraft-server-charts


## ITZG Charts for Minecraft
DAMM, this guy makes everything!
```
helm repo add itzg https://itzg.github.io/minecraft-server-charts/
kubectl apply -f minecraft-namespace.yaml
```

### Install mc-router
```
helm install mc-router itzg/mc-router -f mcrouter-values.yaml -n minecraft
```

### Add TCPRoute for mc-router
```
k apply -f minecraft-tcproute.yaml
```

### Minecraft server #1
https://github.com/itzg/minecraft-server-charts/tree/master/charts/minecraft

```
helm install minecraft `
  --set minecraftServer.eula=true `
  -f minecraft-values.yaml `
  -n minecraft `
  itzg/minecraft
```

## gateway CRD notes
As of 12/31/26, K3s now includes gateway CRD's as part of it's install.  The ``tcproute`` and other 'experimental' routes are now in the standard channel, so nothing special needs to be installed, just k3s and traefik.

## Troubleshooting
```
uv init
uv add mcstatus
uv run mcstatus minecraft.3756home.org:25565 status
```
