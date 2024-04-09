# Kumbernate Protection using NetBackup 

## Method and workflow 

![alt text](image-5.png)


## Deployment – Prerequisites - NBUKops

### Ports Required for Communication

![alt text](image-3.png)

Review the Kubernetes configuration to ensure that the Kubernetes API server port has not been changed from 443 to a non-default port; often 6443 or 8443.

 ### Download Package for respective version 

URL - https://www.veritas.com/support/en_US/downloads

NetBackup KOps package (netbackupkops-10.xx.tar.gz) \
NetBackup Data mover image (veritasnetbackup-datamover-10.xx.tar)

The NetBackup KOps package contains two components \

- netbackupkops.tar.gz : docker image for NetBackup Kubernetes Operator (NetBackup KOps) \
-  netbackupkops-helm-chart: helm chart used in the deployment


### additional notes

- Check the SCL and HCL guide for supported configurations

- The Kubernetes operator requires 10Gi of storage, 100m CPU and 500Mi memory which can go up to a max of 150m CPU and 600mi memory.  All configuration is done during deployment

- The Kubernetes Operator requires administrative privileges to install

- Customers either need access to a local repository is required to place the NBUKops, kube-rbac-proxy image and data mover packages for deployment or have internet  access to the Veritas Customer Repository and use whatever tools the customer generally uses to copy mentioned packages into their local repository

- A namespace should be configured to deploy the NBUKops, kube-rbac-proxy image and Data mover packages

- Primary and Media servers should be created with FQDN, if they are created with short names refer to the Kubernetes Admin guide on troubleshooting NBU servers with short names

- Namespaces with persistent storage must use CSI enabled storage with snapshot support – HCL for details. NBUKops only supports snapshot API version ‘v1’ for backup operations

- All components (NBU Primary, Media, Kops and Data Mover) must be at the same version.

## Deployment (Operator and DataMover)

### Helm 

Before deploying the NetBackup Kubernetes operator, you must install the Helm chart and provide space for persistent volume.

You must deploy the operator in each cluster, where you want to deploy NetBackup

    helm install <plugin-name> -n <namespace>

#### a. Update values.ymal append below and change values 

```
nbsetup:
  replicas: 1
  containers:
    netbackup_config_pod:
      nbprimaryserver: <Primary server >
      nbsha256fingerprint: <FingurePrints>
      k8sCluster: <Cluster FQDN>
      k8sPort: <Cluster Port>
      datamoverimage: <Image Registry Path>/datamover
      storageclassblock: netbackup
      volumesnapshotclassblock: netbackup-snapshot-class
      storageclassfilesystem: NutanixVolumes
      volumesnapshotclassfilesystem: NutanixVolumes
      waitTimeBeforeCleanupMinutes: 20
```

#### b. Update the kops `deployment.yaml` and add the hostAliases in the deployment (DNS is not used)

Include all media server and primary server IP and Hostnames 

```
hostAliases:
- hostnames:
  - backupserver.sample.domain.com
  ip: 10.20.12.13
- hostnames:
  -  mediaserver.sample.domain.com
  ip: 10.21.12.13
```        

### Extract to home dir

1. Extract the package to the home directory. The netbackupkops-helm-chart folder should be in the home directory

2. switch to the cluster where you want to deploy the operator service

        kubectl config use-context <cluster-context-name>

        cd ~

### Add the Kubernetes Operator Into Your Local Registry 

1. Create a secret netbackupkops-docker-cred in the NetBackup namespace.
To log on to the private docker registry, run the command: 

        docker login -u <user name><repo-name>

2. After logging in, the config.json file containing the authorization token is created or updated. To view the config.json file, run the command:

        cat ~/.docker/config.json 
        The output looks like: 
        {
        "auths": { 
                    "https://index.docker.io/v1/": {
                    "auth": "c3R...zE2"
        } } 
        } 

3. To create a secret named netbackupkops-docker-cred in the NetBackup namespace, run the command

        kubectl create secret generic netbackupkops-docker-cred \

        --from-file=.dockerconfigjson=.docker/config.json \

        --type=kubernetes.io/dockerconfigjson -n netbackup

4. To check if the secret netbackupkops-docker-cred is created in the NetBackup namespace, run the command:

        kubectl get secrets -n netbackup

5. load the image to the docker cache and push the image to the docker image repository

        docker load -i <name of the tar files>

        docker tag <image name:tag of the loaded image> <repo-name/image-name:tag-name>

        docker push <repo-name/image-name:tag-name>

6. Open the netbackupkops-helm-chart/values.yaml file in a text editor and then replace the value for image in the manager section, with your image name and tag repo-name/image-name:tag-name and then save the file


7. deploy the NetBackup Kubernetes operator service

        helm install veritas-netbackupkops ./netbackupkops-helm-chart -n netbackup

    Check status `helm list -n netbackup`

    Check release history `helm history veritas-netbackupkops -n netbackup`

### Configure datamover

1. Load Images 

        docker load -i <name of the datamover image tar file> 
        docker tag <datamover image name:tag of the loaded datamover image> <repo-name/image-name:tag-name> 
        docker push <repo-name/image-name:tag-name>  

### Deploy Certificate 

1. create custome resource with name `BackupServerCert`

```
apiVersion: netbackup.veritas.com/v1
kind: BackupServerCert
metadata:
  name: backupservercert-sample-nbca
  namespace: netbackup
spec:
  clusterName: cluster.sample.com
  backupServer: primary.server.sample.com
  certificateOperation: Create | Update | Remove
  certificateType: NBCA | ECA
  nbcaAttributes:
    nbcaCreateOptions:
      secretName: "Secret name consists of token and fingerprint"
    nbcaUpdateOptions:
      secretName: "Secret name consists of token and fingerprint"
      force: true | false
    nbcaRemoveOptions:
      hostID: "hostId of the nbca certificate. You can view on Netbackup UI"
  ecaAttributes:
    ecaCreateOptions:
      ecaSecretName: "Secret name consists of cert, key, passphrase, cacert"
      copyCertsFromSecret: true | false
      isKeyEncrypted: true | false
    ecaUpdateOptions:
      ecaCrlCheck: DISABLE | LEAF | CHAIN  
      ecaCrlRefreshHours: [0,4380]

```

    kubectl create -f BackupServerCert.yaml

2. Provide a token as it is mandatory irrespective of security level

create `Token-fingerprint-secret.yaml`

```
apiVersion: v1
kind: Secret
metadata:
  name: secret-name
  namespace: netbackup
type: Opaque
stringData:
  token: "Authorization token | Reissue token"
  fingerprint: "SHA256 Fingerprint"

```

 run the command: `kubectl create -f Token-fingerprint-secret.yaml`

3. create  `nbca-create-backupservercert.yaml`

```
apiVersion: netbackup.veritas.com/v1
kind: BackupServerCert
metadata:
  name: backupserver-nbca-create
  namespace: netbackup
spec:
  clusterName: <K8 cluster FQDN>
  backupServer: <primary server FQDN>
  certificateOperation: Create
  certificateType: NBCA
  nbcaAttributes:
    nbcaCreateOptions:
      secretName: nbcaSecretName with token and fingerprint
```

run the command: `kubectl create -f nbca-create-backupservercert.yaml`

4. Create configMap for Datamover `configmap.yaml`

-   Add datamover.hostaliases field map with IP addresses to the hostname.
-  Make sure primary server name is as per `nbemmcmd -listhost` 

```
apiVersion: v1
data: 
  datamover.hostaliases: "10.20.12.13=backupserver.sample.domain.com, 
10.21.12.13=mediaserver.sample.domain.com"
  datamover.properties: "image=reg.domain.com/datamover/image:latest"
  version: "1"
kind: ConfigMap
metadata: 
  name: <primary server>
  namespace: netbackup

```

run the command:`kubectl create -f ConfigMap.yaml`

## Add a Kubernetes cluster

Need below data for Tag

    kubectl get secret <[namespace-name]-backup-server-token-<id>> -n netbackup -o yaml

## Create Protection Plan Test Backup 