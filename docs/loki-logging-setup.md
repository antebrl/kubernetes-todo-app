- Grafana adden:
helm repo add grafana https://grafana.github.io/helm-charts

helm repo update

- loki suchen und hinzufügen mit geänderten Werten:

helm search repo loki

helm show values grafana/loki-stack > values.yaml
Anpassen:-> grafana true, latest

- Anwenden:
helm install --values valuess.yaml loki grafana/loki-stack
ODER
helm upgrade --values valuess.yaml loki grafana/loki-stack
ODER
helm upgrade --install loki grafana/loki-stack --set grafana.enabled=true


- Überprüfen:
helm get values loki
kubectl get pods

- Anwenden:
K9s: Grafana Pod weiterleiten

login:
admin
kubectl get secret loki-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo

