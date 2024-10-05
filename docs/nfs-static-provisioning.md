# Google Cloud VM and Kubernetes NFS CSI Setup

This documentation provides a step-by-step guide for setting up a Google Cloud VM instance, configuring NFS storage for Kubernetes, and creating persistent volumes using the NFS CSI driver.

## Prerequisites

- A Google Cloud account with necessary permissions.
- A Kubernetes cluster with `kubectl` access.
  
## 1. Setup New Google Cloud VM Instance with Private Connection to Kubernetes Control Plane

### Steps:
1. Open the Google Cloud Console.
2. Navigate to **Compute Engine** → **VM instances**.
3. Create an instance with connection to the other kubernetes cluster nodes

## 2. Format and Mount a New Google Cloud Drive and Install NFS

### Steps:
1. **Create a new Google Cloud disk**:
   - Navigate to **Compute Engine** → **Disks**.
   - Click **Create Disk**.
   - Choose the size and type of the disk.
   - Attach this disk to your VM instance.

2. **SSH into the VM** and run the following commands to format and mount the new disk:

    ```bash
    sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb
    sudo mkdir -p /mnt/disks/todoapp-database-disk
    sudo mount -o discard,defaults /dev/sdb /mnt/disks/todoapp-database-disk
    sudo chmod a+rw /mnt/disks/todoapp-database-disk
    ```

3. **Install NFS**:

    ```bash
    sudo apt-get update
    sudo apt-get install nfs-kernel-server nfs-common -y
    ```

4. **Configure NFS**:
   Edit the `/etc/exports` file to share the mounted directory:

    ```bash
    sudo nano /etc/exports
    ```

   Add the following line to share the folder over NFS:

    ```
    /mnt/disks/todoapp-database-disk/kubernetes  *(rw,sync,no_subtree_check,no_root_squash)
    ```

5. **Apply the NFS export**:

    ```bash
    sudo /sbin/exportfs -a
    sudo systemctl restart nfs-kernel-server
    ```

6. Ensure the NFS service is active and running:

    ```bash
    sudo systemctl status nfs-kernel-server
    ```

## 3. Install NFS CSI Driver for Kubernetes

### Steps:
1. **Install NFS CSI Driver**:
   Run the following command to install the NFS CSI driver on your Kubernetes cluster:

    ```bash
    curl -skSL https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/deploy/install-driver.sh | bash -s master --
    ```

2. Verify that the CSI driver is installed correctly:

    ```bash
    kubectl get pods -n kube-system
    ```

3. Install NFS client on every node
    ```bash
    sudo apt install nfs-common
    ```

## 4. Setup a StorageClass and PersistentVolumes

Below is an example Kubernetes manifest to create the `StorageClass` and several `PersistentVolumes` connected to the NFS server.

```yaml
---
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
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-0
  annotations:
    pv.kubernetes.io/provisioned-by: nfs.csi.k8s.io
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
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-1
  annotations:
    pv.kubernetes.io/provisioned-by: nfs.csi.k8s.io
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
    volumeHandle: 10.156.0.6/mnt/disks/todoapp-database-disk/kubernetes#todo-app#mongo-vol-1
    volumeAttributes:
      server: 10.156.0.6
      share: /mnt/disks/todoapp-database-disk/kubernetes/todo-app/mongo-vol-1
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-2
  annotations:
    pv.kubernetes.io/provisioned-by: nfs.csi.k8s.io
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
    volumeHandle: 10.156.0.6/mnt/disks/todoapp-database-disk/kubernetes#todo-app#mongo-vol-2
    volumeAttributes:
      server: 10.156.0.6
      share: /mnt/disks/todoapp-database-disk/kubernetes/todo-app/mongo-vol-2
```

## 5. Setup StatfulSet with Replicas

After successfully creating the PersistentVolumes we can create a StatefulSet with our replicas. Keep in mind here that we can only create the same amount of replicas as Volumes. Because otherwise we can't satisfy the PersistentVolumeClaims of the Replicas.

```yaml
---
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