This document tries listing all the steps involved for deploying an MinIO instance with KES (Keys Encryption System). This KES would be backed by HashiCorp Vault underneath.

Below stages are involved for setting and verifying the above. Follow these steps -

### Setups a k8s cluster
We will use `kind` to deploy a k8s cluster as below

```
$ cat > kind-config.yaml <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
  - role: worker
EOF

$ kind create cluster --config kind-config.yml
```

### Deploy MinIO Operator
We will use `kustomization` plugin for deployment of MinIO operator. Execute the below command to deploy the operator in `kind` cluster

```
$ kubectl apply -k github.com/minio/operator
```
Wait for all the PODs to come online in namespace `minio-operator`

### Deploy HashiCorp Vault in cluster
### Deploy KES
### Verify