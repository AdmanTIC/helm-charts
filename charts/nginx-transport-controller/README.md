# NGINX Transport Controller Helm Chart

## Ignorer des ports

`args.ignoredPorts` liste les ports que le contrôleur doit laisser de côté
(argument `-i` de l'image, à partir de `v0.5`). Vide par défaut : aucun port
ignoré, l'argument n'est pas passé. Cas typique : HTTP/HTTPS désormais servis
par Traefik, NGINX ne gardant que les flux TCP/UDP.

```yaml
image:
  tag: "v0.5"            # première image qui connaît `-i`
args:
  ignoredPorts: [80, 443] # ou [80, "443/tcp", "443/udp"]
```

- Ports ignorés jamais ajoutés au Service NGINX (y compris http/80 et https/443,
  ajoutés d'office sinon).
- Une `NginxTransportIngress` dont l'`externalPort` est ignoré est écartée des
  ConfigMaps tcp/udp (warning dans les logs du contrôleur).
- Un port déjà présent sur le Service n'est **pas** retiré : le retirer de la
  définition du Service (chart ingress-nginx :
  `controller.service.enableHttp` / `enableHttps: false`).

**Guard** : si `args.ignoredPorts` est renseigné avec un `image.tag` de forme
`vX[.Y[.Z]]` antérieur à `v0.5`, le rendu échoue (`helm template`/`upgrade`,
sync ArgoCD) au lieu de déployer un pod qui planterait sur l'argument `-i`
inconnu. Un tag libre (sha, build de dev) n'est pas vérifié.
