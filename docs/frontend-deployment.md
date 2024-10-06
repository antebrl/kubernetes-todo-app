Das Frontend-Deployment stellt die Benutzeroberfläche der "todo-app" in drei Replikaten bereit und ermöglicht den Zugriff über einen NodePort-Service. Die Umgebungskonfiguration verbindet das Frontend mit dem Backend-Service im Cluster. Zudem setzt das Deployment auf Ressourcenbeschränkungen, um den Container effizient zu betreiben. Die NetworkPolicy stellt sicher, dass der eingehende Traffic nur den gewünschten Port erreicht, was die Sicherheit des Frontends verbessert.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
  namespace: todo-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend-deployment
  template:
    metadata:
      labels:
        app: frontend-deployment
    spec:
      containers:
      - name: frontend-container
        image: registry.code.fbi.h-da.de/devops_kubernetes/kub_project/development-frontend-container:latest
        imagePullPolicy: Always
        env:  
        - name: REACT_APP_BACKEND_URL
          value: "http://backend-service:8000/"
        ports:
        - containerPort: 80  
        resources:
          requests:
            cpu: "200m"         
            memory: "256Mi"      
          limits:
            cpu: "500m"        
            memory: "512Mi"
      imagePullSecrets:
      - name: gitlab-registry-key

---

apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: todo-app
spec:
  type: NodePort
  ports:
  - port: 80                
    targetPort: 80  
    nodePort: 30080               
  selector:
    app: frontend-deployment
  sessionAffinity: ClientIP  

---

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-traffic-to-frontend
  namespace: todo-app
spec:
  podSelector:
    matchLabels:
      app: frontend-deployment
  policyTypes:
  - Ingress
  ingress:
  - from:
    - ipBlock:
        cidr: 0.0.0.0/0  # change to internal ip range later on
    ports:
    - protocol: TCP
      port: 80
```


