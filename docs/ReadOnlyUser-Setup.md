Create a read-only user in Kubernetes
- Create a Namespace:

kubectl create namespace kube-support-namespace

- Create a ClusterRole: 
kubectl apply -f kube-reader-cluster-role.yml

- Create a certificate request:

openssl req -new -newkey rsa:4096 -nodes -keyout kube-support.key -out kube-support.csr -subj "/CN=kube-support/O=readers"
csr=$(cat kube-support.csr | base64 | tr -d '\n')


kubectl apply -f certificate-signing-request.yml

kubectl get certificatesigningrequests.certificates.k8s.io

- Approve:

kubectl certificate approve kube-support-reader-access

- Retrieve the crt:

kubectl get csr kube-support-reader-access -o jsonpath='{.status.certificate}' | base64 --decode > kube-support.crt

- Edit the Config:

cd .\kube

nano config

Add:
contexts:
- context:
    cluster: kubernetes
    namespace: kube-support-namespace
    user: kube-support
  name: kube-support-context

---

users:
- name: kube-support
  user:
    client-certificate: /home/dawid/kube-support.crt
    client-key: /home/dawid/kube-support.key


- Bind the kube-support user to the kube-reader-cluster-role:

kubectl create clusterrolebinding kube-support-kube-reader --clusterrole=kube-reader-cluster-role --user=kube-support

