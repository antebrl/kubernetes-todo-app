
Das **Backend-Deployment** stellt das Backend der "todo-app" als Container bereit und verbindet es mit der MongoDB-Datenbank. Durch die Replikate wird die Verfügbarkeit erhöht, und der NodePort-Service ermöglicht den Zugriff auf das Backend von außen. Die Netzwerk-Policy definiert, welche Arten von eingehendem Datenverkehr erlaubt sind, wodurch die Sicherheit gesteigert wird.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
  namespace: todo-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend-deployment
  template:
    metadata:
      labels:
        app: backend-deployment
    spec:
      containers:
      - name: backend-container
        image: registry.code.fbi.h-da.de/devops_kubernetes/kub_project/development-backend-container:latest
        imagePullPolicy: Always
        env:
        - name: MONGO_URL
          value: "mongodb://mongo-statefulset-0.mongo-service.todo-app.svc.cluster.local:27017,mongo-statefulset-1.mongo-service.todo-app.svc.cluster.local:27017,mongo-statefulset-2.mongo-service.todo-app.svc.cluster.local:27017/?replicaSet=rs0"
        - name: DATABASE_NAME
          value: "todo_app"
        - name: COLLECTION_NAME
          value: "todo_items"
        ports:
        - containerPort: 8000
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
  name: backend-service
  namespace: todo-app
spec:
  type: NodePort
  ports:
  - port: 8000                
    targetPort: 8000  
    nodePort: 30090          
  selector:
    app: backend-deployment

---

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-traffic-to-backend
  namespace: todo-app
spec:
  podSelector:
    matchLabels:
      app: backend-deployment
  policyTypes:
  - Ingress
  ingress:
  - from:
    - ipBlock:
        cidr: 0.0.0.0/0  
    ports:
    - protocol: TCP
      port: 8000
```


