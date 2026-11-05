# Helm

https://rol.redhat.com/rol/app/courses/do280-4.22/pages/ch02s03


helm show chart foobar
helm show values foobar

helm add NAME REPO
helm list
helm update
helm remove REPO


helm repo add foobar https://charts.openshift.io/


## Installing

`helm install <release-name> <chart-reference> --dry-run --values my-values.yaml`

Every install creates a release, to view the releases run
`helm list`
```bash
NAME         NAMESPACE   REVISION  ...  STATUS     CHART            APP VERSION
my-release   example     1         ...  deployed   example-4.12.1   1.8.10
```

## Upgrading

helm 