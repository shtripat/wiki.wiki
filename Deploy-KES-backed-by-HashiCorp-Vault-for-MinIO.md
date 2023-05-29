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
We will use https://github.com/scriptcamp/kubernetes-vault.git for setting up a HashiCorp Vault in `kind` cluster. Follow the below steps -

Step-1: Clone the repo

```
$ git clone https://github.com/scriptcamp/kubernetes-vault.git
$ cd kubernetes-vault/vault-manifests
```

Step-2: Setup RBAC (role bindings and service accounts)

```
$ kubectl apply -f rbac.yml
```

Step-3: Create Vault config maps

```
$ kubectl apply -f configmap.yaml
```

Step-4: Deploy Vault services

```
$ kubectl apply -f services.yaml
```

Step-5: As Vault is stateful service, we need to setup stateful set for the same. Execute the below command for the same

```
$ kubectl apply -f statefulset.yaml
```

Step-6: Unseal and initialize Vault

```
$ kubectl exec vault-0 -- vault operator init -key-shares=1 -key-threshold=1 -format=json > keys.json

$ VAULT_UNSEAL_KEY=$(cat keys.json | jq -r ".unseal_keys_b64[]")
$ echo $VAULT_UNSEAL_KEY

$ VAULT_ROOT_KEY=$(cat keys.json | jq -r ".root_token")
$ echo $VAULT_ROOT_KEY

$ kubectl exec vault-0 -- vault operator unseal $VAULT_UNSEAL_KEY
```

Execute inside the vault POD `vault-0` before below steps
```
$ kubectl exec -it vault-0 -- /bin/sh
```

Step-7: Enable K/V backend

```
$ vault secrets enable -version=1 kv
```

Step-8: Create policy

```
$ cat > kes-policy.hcl <<EOF
path "kv/*" {
   capabilities = [ "create", "read", "delete" ]
}

$ vault policy write kes-policy kes-policy.hcl
```

Step-9: Enable AppRole authentication

```
$ vault auth enable approle
```

Step-10: Create KES role and attach policy to it

```
$ vault write auth/approle/role/kes-server token_num_uses=0  secret_id_num_uses=0  period=5m
$ vault write auth/approle/role/kes-server policies=kes-policy
```

Step-11: Generate app-role ID and secret, and take a note of values

```
$ vault read auth/approle/role/kes-server/role-id
Key        Value
---        -----
role_id    b484633b-8965-08dd-0e24-d6973e6be2d2

$ vault write -f auth/approle/role/kes-server/secret-id 
Key                   Value
---                   -----
secret_id             7fd44d44-a3f1-a013-1f40-e1952496c416
secret_id_accessor    b5ee0c97-5ffc-b9a7-fe0b-763757fe1033
secret_id_ttl         0s
```

### Deploy KES
We will deploy KES using `ksutomization` plugin. Follow the below steps for the same

Step-1: Clone the MinIO repo locally

```
$ git clone https://github.com/minio/operator.git
$ cd operator
```

Step-2: Update the `examples/kustomization/tenant-kes-encryption/kes-configuration-secret.yaml` and set the `KES` values as below

```yaml
    keystore:
      ## KES configured with fs (File System mode) doesnt work in Kubernetes environments and it's not recommended
      ## use a real KMS
      # fs:
      #   path: "./keys" # Path to directory. Keys will be stored as files. Not Recommended for Production.
      vault:
        endpoint: "http://vault.default.svc.cluster.local:8200" # The Vault endpoint
        namespace: "default" # An optional Vault namespace. See: https://www.vaultproject.io/docs/enterprise/namespaces/index.html
        prefix: "my-minio"    # An optional K/V prefix. The server will store keys under this prefix.
        approle:    # AppRole credentials. See: https://www.vaultproject.io/docs/auth/approle.html
          id: "b484633b-8965-08dd-0e24-d6973e6be2d2"      # Your AppRole Role ID
          secret: "7fd44d44-a3f1-a013-1f40-e1952496c416"  # Your AppRole Secret ID
          retry: 15s  # Duration until the server tries to re-authenticate after connection loss.
        tls:        # The Vault client TLS configuration for mTLS authentication and certificate verification
          key: ""     # Path to the TLS client private key for mTLS authentication to Vault
          cert: ""    # Path to the TLS client certificate for mTLS authentication to Vault
          ca: ""      # Path to one or multiple PEM root CA certificates
        status:     # Vault status configuration. The server will periodically reach out to Vault to check its status.
          ping: 10s   # Duration until the server checks Vault's status again.
```

Step-3: Deploy the `KES` service now with MinIO tenant

```
$ kubectl apply -k operator/examples/kustomization/tenant-kes-encryption
```

This would deploy `KES` and MinIO pods as below
```
$ kubectl get pods -n tenant-kms-encrypted
NAME               READY   STATUS    RESTARTS       AGE
myminio-kes-0      1/1     Running   0              104m
myminio-kes-1      1/1     Running   0              104m
myminio-pool-0-0   2/2     Running   0              101m
myminio-pool-0-1   2/2     Running   0              102m
myminio-pool-0-2   2/2     Running   3 (102m ago)   103m
myminio-pool-0-3   2/2     Running   4 (102m ago)   104m
```
Your MinIO deployment with KES is up and running now :+1: 

### Verify
Make sure all the MinIO tenant pods, KES pods and operator pods are up and running without any errors

```
$ kubectl get pods -n minio-operator                                                                                                                            NAME                              READY   STATUS    RESTARTS   AGE
console-6459d44b76-fgwbt          1/1     Running   0          5h29m
minio-operator-5668d46f98-9p2wm   1/1     Running   0          5h29m
minio-operator-5668d46f98-pm98s   1/1     Running   0          5h29m

$ kubectl get pods -n tenant-kms-encrypted
NAME               READY   STATUS    RESTARTS       AGE
myminio-kes-0      1/1     Running   0              116m
myminio-kes-1      1/1     Running   0              116m
myminio-pool-0-0   2/2     Running   0              113m
myminio-pool-0-1   2/2     Running   0              114m
myminio-pool-0-2   2/2     Running   3 (114m ago)   115m
myminio-pool-0-3   2/2     Running   4 (114m ago)   116m

$ k get pods -n default
NAME         READY   STATUS    RESTARTS   AGE
vault-0      1/1     Running   0          4h39m
```

Verify the `kes` pod logs with entries as below

```
$ kubectl logs myminio-kes-0 -n tenant-kms-encrypted                                                                                                            Copyright   MinIO, Inc.           https://min.io
License     GNU AGPLv3            https://www.gnu.org/licenses/agpl-3.0.html
Version     2023-04-18T19-36-09Z  linux/amd64

KMS         Hashicorp Vault: http://vault.default.svc.cluster.local:8200
Endpoints   https://127.0.0.1:7373
            https://10.244.3.55:7373

Admin       _                     [ disabled ]
Mem Lock    off                   Failed to lock RAM pages. Consider granting CAP_IPC_LOCK

{"time":"2023-05-29T07:51:31.333681336Z","request":{"ip":"10.244.1.47","path":"/v1/key/create/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":400,"time":2871000}}
{"time":"2023-05-29T07:51:32.191375099Z","request":{"ip":"10.244.3.54","path":"/v1/identity/self/describe","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":18000}}
{"time":"2023-05-29T07:51:32.191784146Z","request":{"ip":"10.244.3.54","path":"/v1/key/create/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":400,"time":1739000}}
{"time":"2023-05-29T07:52:01.890935905Z","request":{"ip":"10.244.3.54","path":"/v1/key/generate/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":1888000}}
{"time":"2023-05-29T07:52:02.145905494Z","request":{"ip":"10.244.1.47","path":"/v1/key/generate/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":62000}}
{"time":"2023-05-29T07:52:02.162627602Z","request":{"ip":"10.244.1.47","path":"/v1/key/generate/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":62000}}
{"time":"2023-05-29T07:52:04.850766874Z","request":{"ip":"10.244.3.54","path":"/v1/key/decrypt/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":68000}}
{"time":"2023-05-29T07:52:04.857285115Z","request":{"ip":"10.244.3.54","path":"/v1/key/decrypt/my-minio-key","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":53000}}
{"time":"2023-05-29T07:52:07.753077729Z","request":{"ip":"10.244.2.35","path":"/v1/identity/self/describe","identity":"f9daf353b4bb9bba772a369b621a258c9464322c85d1ac9d2aafd29afdb96ea6"},"response":{"code":200,"time":7000}}
```

Try creating sample bucket and load/retrieve objects from a debug pod which has `mc` installed

```
$ kubectl exec -it pod/ubuntu-pod -n default -- bash                                                                                                   

root@ubuntu-pod:/# mc alias ls myminio
myminio
  URL       : https://myminio-pool-0-0.myminio-hl.tenant-kms-encrypted.svc.cluster.local:9000
  AccessKey : minio
  SecretKey : minio123
  API       : s3v4
  Path      : auto

root@ubuntu-pod:/# mc ls myminio

root@ubuntu-pod:/# mc mb myminio/encryptedbucket
Bucket created successfully `myminio/encryptedbucket`.

root@ubuntu-pod:/# mc admin kms key create myminio encrypted-bucket-key
Created master key `encrypted-bucket-key` successfully

root@ubuntu-pod:/# echo "Hello" >> file1.txt

root@ubuntu-pod:/# mc cp file1.txt myminio/encryptedbucket
/file1.txt:                            6 B / 6 B ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 344 B/s 0sroot@ubuntu-pod:/# mc ls myminio/encryptedbucket
[2023-05-29 10:25:01 UTC]     6B STANDARD file1.txt

root@ubuntu-pod:/# mc cat myminio/encryptedbucket/file1.txt
Hello

root@ubuntu-pod:/# mc admin kms key status myminio encrypted-bucket-key
Key: encrypted-bucket-key
   - Encryption ✔
   - Decryption ✔

root@ubuntu-pod:/# mc stat myminio/encryptedbucket/file1.txt
Name      : file1.txt
Date      : 2023-05-29 10:25:01 UTC 
Size      : 6 B    
ETag      : 27e775e1a5d22463e4cd39f12ce14ea0 
Type      : file 
Metadata  :
  Content-Type: text/plain 
Encrypted :
  X-Amz-Server-Side-Encryption               : aws:kms 
  X-Amz-Server-Side-Encryption-Aws-Kms-Key-Id: arn:aws:kms:encrypted-bucket-key 
```