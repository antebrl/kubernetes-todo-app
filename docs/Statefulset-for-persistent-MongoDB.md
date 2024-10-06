The mongo-service serves to expose MongoDB instances running in a StatefulSet within the todo-app namespace. It is configured as a ClusterIP type with clusterIP: None, making it a **headless service**. This allows direct access to the MongoDB pods without assigning a stable IP, enabling them to communicate with each other directly using their individual pod IPs. This is particularly useful for facilitating operations like sharding or replication in MongoDB.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo-service
  namespace: todo-app
spec:
  type: ClusterIP
  clusterIP: None
  selector:
    app: mongo-statefulset
  ports:
    - port: 27017
      protocol: TCP
      targetPort: 27017
```

---------------------------------

This **StorageClass** is used to provision NFS-backed persistent volumes dynamically for pods that require persistent storage. By using this configuration, you can manage storage resources efficiently, allowing for easy scaling and data persistence across container restarts. The Retain policy ensures that data remains intact even after PVCs are deleted, providing a safeguard for important data.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: 10.156.0.6
  share: /mnt/disks/todoapp-database-disk/kubernetes/todo-app
reclaimPolicy: Retain
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
```


---------------------------------

This **PersistentVolume** is designed to provide persistent storage for applications running in a Kubernetes cluster, utilizing NFS for data storage. By defining a PV with specific attributes, Kubernetes enables pods to access and use this storage reliably. The Retain reclaim policy ensures that the data remains intact after the associated PVC is deleted, which is useful for preserving important data across lifecycle events. We made sure, that there is one different Persistent Volume for each mongodb-pod. 

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  annotations:
    pv.kubernetes.io/provisioned-by: nfs.csi.k8s.io
  name: pv-nfs-0
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs-csi
  mountOptions:
    - nfsvers=4.1
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: 10.156.0.6/mnt/disks/todoapp-database-disk/kubernetes#todo-app#mongo-vol-0
    volumeAttributes:
      server: 10.156.0.6
      share: /mnt/disks/todoapp-database-disk/kubernetes/todo-app/mongo-vol-0
```

---------------------------------

This **StatefulSet** configuration will deploy three replicas of MongoDB, each running as part of a replica set named rs0. The MongoDB(Image 8.0.0) instances will use persistent storage backed by NFS(see@ nfs-static-provisioning.md), ensuring that data persists across pod restarts. The liveness and readiness probes will help manage the health of the MongoDB instances, ensuring that only healthy pods receive traffic.


```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo-statefulset
  namespace: todo-app
spec:
  serviceName: mongo-service
  replicas: 3
  selector:
    matchLabels:
      app: mongo-statefulset
  template:
    metadata:
      labels:
        app: mongo-statefulset
    spec:
      containers:
        # Hauptcontainer für MongoDB
        - name: mongo
          image: mongo:8.0.0
          command: 
            - mongod 
            - "--bind_ip_all"
            - "--replSet"
            - "rs0"
          ports:
            - containerPort: 27017
          volumeMounts:
            - name: mongodatavol
              mountPath: /data/db
          livenessProbe:
            exec:
              command:
                - mongo
                - --disableImplicitSessions
                - --eval
                - "db.adminCommand('ping')"
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            successThreshold: 1
            failureThreshold: 6
          readinessProbe:
            exec:
              command: ["sh", "-c", "mongo --eval 'rs.isMaster()' || mongod --version"]
            initialDelaySeconds: 5
            timeoutSeconds: 5
      volumes:
        - name: mongodatavol
          persistentVolumeClaim:
            claimName: mongo-nfs-pvc
  volumeClaimTemplates:
  - metadata:
      name: mongodatavol
      namespace: todo-app
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
      storageClassName: nfs-csi
```


---------------------------------


After Statefulset is deployed: Login to mongoDB Container with:

mongosv inside the Container or  kubectl exec -it <POD_NAME> -n <NAMESPACE> -- mongo
 
initiate primary/RW and secondary/R permissions by priority once:

```shell
rs.initiate(
 {
  _id: "rs0",
  members: [
   { _id: 0, host: "mongo-statefulset-0.mongo-service.todo-app.svc.cluster.local:27017", priority: 2 },
   { _id: 1, host: "mongo-statefulset-1.mongo-service.todo-app.svc.cluster.local:27017", priority: 1 },
   { _id: 2, host: "mongo-statefulset-2.mongo-service.todo-app.svc.cluster.local:27017", priority: 1 }
  ]
 }
)
```

Due to permanent storage later deployments are automatically primary and secondary users of the storage! 
After this you can check if the Roles are correct (1 Primary) with:

```shell
rs.status()
```

Now your MongoDB should be configured correctly.
