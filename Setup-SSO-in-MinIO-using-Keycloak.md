This document explains steps involved in setting up SSO based out of Keycloak for MinIO in development mode. Other integrations are possible and they are out of scope for this document.

Below are steps involved for setting up a Keycloak in KIND based k8s cluster with MinIO.

Step-1: Create a kind cluster suing below configuration
```
$ kind create cluster --config kind-config.yaml
```

```
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
  - role: worker

```

Step-2: Create an ephemeral postgres pod for storage to be used by keycloak. A persistent one is suggested for production setup always

```
cat <<EOF >> example-postgres.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgresql-db
spec:
  serviceName: postgresql-db-service
  selector:
    matchLabels:
      app: postgresql-db
  replicas: 1
  template:
    metadata:
      labels:
        app: postgresql-db
    spec:
      containers:
        - name: postgresql-db
          image: postgres:latest
          env:
            - name: POSTGRES_PASSWORD
              value: testpassword
            - name: PGDATA
              value: /data/pgdata
            - name: POSTGRES_DB
              value: keycloak
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-db
spec:
  selector:
    app: postgresql-db
  type: LoadBalancer
  ports:
  - port: 5432
    targetPort: 5432
EOF

kubectl apply -f example-postgres.yaml
```

Step-3: Create a DB secret

```
$ kubectl create secret generic keycloak-db-secret \                                                                           main 
  --from-literal=username=postgres \
  --from-literal=password=testpassword
```

Step-4: Create keycloak CRDs needed for keycloak to work

```
$ kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/21.0.1/kubernetes/keycloaks.k8s.keycloak.org-v1.yml
$ kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/21.0.1/kubernetes/keycloakrealmimports.k8s.keycloak.org-v1.yml
$ kubectl apply -f https://raw.githubusercontent.com/keycloak/keycloak-k8s-resources/21.0.1/kubernetes/kubernetes.yml
```

Step-5: Create keycloak instance now

```
cat <<EOF >> example-kc.yaml
apiVersion: k8s.keycloak.org/v2alpha1
kind: Keycloak
metadata:
  name: example-kc
spec:
  instances: 1
  db:
    vendor: postgres
    host: postgres-db
    usernameSecret:
      name: keycloak-db-secret
      key: username
    passwordSecret:
      name: keycloak-db-secret
      key: password
  ingress:
    enabled: false
  http:
    httpEnabled: true
  hostname:
    hostname: test.keycloak.org
    strict: false
    strictBackchannel: false
  additionalOptions:
    - name: hostname-strict-https
      value: "false"
    - name: hostname-port
      value: "8080"
EOF

kubectl apply -f example-kc.yaml
```

Step-6: Verify that keycloak instance is ready

```
$ kubectl get keycloaks/example-kc -o go-template='{{range .status.conditions}}CONDITION: {{.type}}{{"\n"}}  STATUS: {{.status}}{{"\n"}}  MESSAGE: {{.message}}{{"\n"}}{{end}}'

CONDITION: Ready
  STATUS: true
  MESSAGE:
CONDITION: HasErrors
  STATUS: false
  MESSAGE:
CONDITION: RollingUpdate
  STATUS: false
  MESSAGE:
```

Step-7: Get keycloak admin creds (this gets crated initially as part of keycloak instance creaton). Take a note of these values

```
$ kubectl get secret example-kc-initial-admin -o jsonpath='{.data.username}' | base64 --decode
$ kubectl get secret example-kc-initial-admin -o jsonpath='{.data.password}' | base64 --decode
```

Step-8: Use port-forward to expose keycloak service and open keycloak admin console and login using above creds from step-6

```
kubectl port-forward svc/example-kc-service 8080:8080
http://test.keycloak.org:8080/admin/master/console/
```

Step-9: Create a new client say `my-client` with `Client authentication` = ON and `Service accounts roles` selected

Step-10: Take a copy of client secret

Step-11: Under `Service account roles` assign `default-roles-master` and `admin`

Step-12: Get bearer token for the client to use curl commands

```
$ curl -k -d "client_id=my-client" -d "client_secret=Pl76p8mABWZdBrFjYX3TCIhrpXDEEbMp" -d "grant_type=client_credentials"   "http://test.keycloak.org:8080/realms/master/protocol/openid-connect/token"

{"access_token":"eyJhbGci....","expires_in":3600,"refresh_expires_in":0,"token_type":"Bearer","not-before-policy":0,"scope":"email profile"}
```

Step-13: Open http://test.keycloak.org:8080/realms/master/.well-known/openid-configuration and verify `authorization_endpoint` and `jwks_uri` are there in output JSON

Step-14: To use a user detail using curl, use below command (the user ID can be taken from admin console)

```
curl -k  -H "Authorization: Bearer eyJhbGci...."   "http://test.keycloak.org:8080/admin/realms/master/users/f08f32b5-b663-4cdb-8474-6ef40a0bf683"
```

Step-15: Under `Client Scopes` --> my-client-dedicated --> Mappers --> add mapper with below details

```
Mapper Type=User Attribute
Name=my-mapper
User Attribute=policy
Token Claim Type=policy
Clain JSON Type= String
Add to ID Token, Add to access token, Add to userinfo --> ON
```

Step-16: Under `Client Scopes` --> my-client-dedicated --> Scope
* Disable `Full scope allowed`
* Assign roles `default-roles-master` and `admin`

Step-17: Under Users --> service-account-my-client --> Attributes
* Add policy `readwrite`

Step-18: Under Clients --> my-client --> Settings
* Set `Valid redirect URIs` ON
* Advanced settings--
  `Access Token Lifespan - Expires in 1 hours`

Step-19: Deploy MinIO operator

```
$ kubectl apply -k github.com/minio/operator/resources/\?ref\=v4.5.8
```

Step-20: Use port-forward to access MinIO service and create an alias for the the same using `mc`

Step-21: Use below command to set the openid identity for the MinIO instance

```
$ mc admin config set ALIAS/ identity_openid config_url="http://test.keycloak.org:8080/realms/master/.well-known/openid-configuration" client_id="my-client" client_secret="envXgtu6fgwTjBAN2rrEf6qFbbGJ0r9L"
```

Step-22: Open MinIO console and use `Login with SSO`. Use admin creds from step-6 to login