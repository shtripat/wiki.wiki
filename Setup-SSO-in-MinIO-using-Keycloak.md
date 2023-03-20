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
