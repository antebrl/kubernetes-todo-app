Promotheus + Grafana Setup:

curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash

helm version

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install devops-prom-stack prometheus-community/kube-prometheus-stack

kubectl --namespace default get pods -l "release=devops-prom-stack" (kubectl get pods -l "release=devops-prom-stack")


k9s

:svc

devops-prom-stack-grafana + devops-prom-stacl-kube-pro-prometheus -> Portweiterleitung 3000 und 9090

Grafana:
http://localhost:3000/login
Zugangsdaten:
kubectl get secrets devops-prom-stack-grafana -o jsonpath="{.data.admin-user}" | base64 --decode ; echo  -> admin

kubectl get secrets devops-prom-stack-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo -> prom-operator


Promotheus:
http://127.0.0.1:9090/graph?g0.expr=&g0.tab=1&g0.display_mode=lines&g0.show_exemplars=0&g0.range_input=1h