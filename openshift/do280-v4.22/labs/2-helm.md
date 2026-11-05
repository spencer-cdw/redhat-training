# helm

helm repo list
helm repo add do280-repo http://helm.lab.example.com/charts

helm search repo --versions
helm show values do280-repo/etherpad --version 0.0.6

touch values.yaml
```yaml
image:
  repository: registry.lab.example.com:8443/etherpad
  name: etherpad
  tag: 1.8.18
route:
  host: development-etherpad.apps.lab.example.com
```

oc new-project packaged-charts-development
helm install example-app do280-repo/etherpad -f values.yaml --version 0.0.6

oc get route
helm list
helm search repo --versions
helm upgrade example-app do280-repo/etherpad -f values.yaml --version 0.0.7
helm list


oc new-project packaged-charts-production

vim values.yaml
```yaml
image:
  repository: registry.lab.example.com:8443/etherpad
  name: etherpad
  tag: 1.8.18
route:
  host: etherpad.apps.lab.example.com
```

helm install production do280-repo/etherpad -f values.yaml --version 0.0.7
curl https://etherpad.apps.lab.example.com

helm upgrade production do280-repo/etherpad -f values.yaml