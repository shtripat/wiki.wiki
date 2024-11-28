# Deploy AIStor using local registry

## Step-1

Create kind cluster using local Docker registry through below bash script

```bash
#!/bin/sh
set -o errexit

# 1. Create registry container unless it already exists
reg_name='kind-registry'
reg_port='5001'
if [ "$(docker inspect -f '{{.State.Running}}' "${reg_name}" 2>/dev/null || true)" != 'true' ]; then
  docker run \
    -d --restart=always -p "127.0.0.1:${reg_port}:5000" --network bridge --name "${reg_name}" \
    registry:2
fi

# 2. Create kind cluster with containerd registry config dir enabled
# TODO: kind will eventually enable this by default and this patch will
# be unnecessary.
#
# See:
# https://github.com/kubernetes-sigs/kind/issues/2875
# https://github.com/containerd/containerd/blob/main/docs/cri/config.md#registry-configuration
# See: https://github.com/containerd/containerd/blob/main/docs/hosts.md
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
containerdConfigPatches:
- |-
  [plugins."io.containerd.grpc.v1.cri".registry]
    config_path = "/etc/containerd/certs.d"
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
      - containerPort: 30080
        hostPort: 30080
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30081
        hostPort: 30081
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30082
        hostPort: 30082
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30083
        hostPort: 30083
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30084
        hostPort: 30084
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30085
        hostPort: 30085
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30086
        hostPort: 30086
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30090
        hostPort: 30090
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30091
        hostPort: 30091
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30092
        hostPort: 30092
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30093
        hostPort: 30093
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30094
        hostPort: 30094
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30095
        hostPort: 30095
        listenAddress: "0.0.0.0"
        protocol: TCP
      - containerPort: 30096
        hostPort: 30096
        listenAddress: "0.0.0.0"
        protocol: TCP
  - role: worker
  - role: worker
  - role: worker
  - role: worker
EOF

# 3. Add the registry config to the nodes
#
# This is necessary because localhost resolves to loopback addresses that are
# network-namespace local.
# In other words: localhost in the container is not localhost on the host.
#
# We want a consistent name that works from both ends, so we tell containerd to
# alias localhost:${reg_port} to the registry container when pulling images
REGISTRY_DIR="/etc/containerd/certs.d/localhost:${reg_port}"
for node in $(kind get nodes); do
  docker exec "${node}" mkdir -p "${REGISTRY_DIR}"
  cat <<EOF | docker exec -i "${node}" cp /dev/stdin "${REGISTRY_DIR}/hosts.toml"
[host."http://${reg_name}:5000"]
EOF
done

# 4. Connect the registry to the cluster network if not already connected
# This allows kind to bootstrap the network but ensures they're on the same network
if [ "$(docker inspect -f='{{json .NetworkSettings.Networks.kind}}' "${reg_name}")" = 'null' ]; then
  docker network connect "kind" "${reg_name}"
fi

# 5. Document the local registry
# https://github.com/kubernetes/enhancements/tree/master/keps/sig-cluster-lifecycle/generic/1755-communicating-a-local-registry
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: local-registry-hosting
  namespace: kube-public
data:
  localRegistryHosting.v1: |
    host: "localhost:${reg_port}"
    help: "https://kind.sigs.k8s.io/docs/user/local-registry/"
EOF
```

Source: https://kind.sigs.k8s.io/docs/user/local-registry/

## Step-2

Download the images from quay.io, re-tag them and load to the local registry

```bash
docker pull quay.io/minio/aistor:RELEASE.2024-11-13T18-25-24Z
docker tag quay.io/minio/aistor:RELEASE.2024-11-13T18-25-24Z localhost:5001/minio/aistor:RELEASE.2024-11-13T18-25-24Z
docker push localhost:5001/minio/aistor:RELEASE.2024-11-13T18-25-24Z

docker pull quay.io/minio/aistor/minio:RELEASE.2024-11-26T00-26-44Z
docker tag quay.io/minio/aistor/minio:RELEASE.2024-11-26T00-26-44Z localhost:5001/minio/aistor/minio:RELEASE.2024-11-26T00-26-44Z
docker push localhost:5001/minio/aistor/minio:RELEASE.2024-11-26T00-26-44Z

docker pull quay.io/minio/aistor/minkms:RELEASE.2024-11-06T15-52-17Z
docker tag quay.io/minio/aistor/minkms:RELEASE.2024-11-06T15-52-17Z localhost:5001/minio/aistor/minkms:RELEASE.2024-11-06T15-52-17Z
docker push localhost:5001/minio/aistor/minkms:RELEASE.2024-11-06T15-52-17Z

docker pull quay.io/minio/aistor/mincat:RELEASE.2024-11-11T00-54-08Z
docker tag quay.io/minio/aistor/mincat:RELEASE.2024-11-11T00-54-08Z localhost:5001/minio/aistor/mincat:RELEASE.2024-11-11T00-54-08Z
docker push localhost:5001/minio/aistor/mincat:RELEASE.2024-11-11T00-54-08Z

docker pull quay.io/minio/aistor/mc:RELEASE.2024-11-26T00-50-31Z
docker tag quay.io/minio/aistor/mc:RELEASE.2024-11-26T00-50-31Z localhost:5001/minio/aistor/mc:RELEASE.2024-11-26T00-50-31Z
docker push localhost:5001/minio/aistor/mc:RELEASE.2024-11-26T00-50-31Z

docker pull quay.io/minio/aistor/minwall:RELEASE.2024-11-01T19-53-30Z
docker tag quay.io/minio/aistor/minwall:RELEASE.2024-11-01T19-53-30Z localhost:5001/minio/aistor/minwall:RELEASE.2024-11-01T19-53-30Z
docker push localhost:5001/minio/aistor/minwall:RELEASE.2024-11-01T19-53-30Z

docker pull quay.io/minio/aistor/observe:RELEASE.2024-11-09T01-26-45Z
docker tag quay.io/minio/aistor/observe:RELEASE.2024-11-09T01-26-45Z localhost:5001/minio/aistor/observe:RELEASE.2024-11-09T01-26-45Z
docker push  localhost:5001/minio/aistor/observe:RELEASE.2024-11-09T01-26-45Z

docker pull quay.io/minio/aistor/operator:RELEASE.2024-11-13T09-02-52Z
docker tag quay.io/minio/aistor/operator:RELEASE.2024-11-13T09-02-52Z localhost:5001/minio/aistor/operator:RELEASE.2024-11-13T09-02-52Z
docker push localhost:5001/minio/aistor/operator:RELEASE.2024-11-13T09-02-52Z

docker pull quay.io/minio/aistor/operator-sidecar:RELEASE.2024-11-12T19-47-18Z
docker tag quay.io/minio/aistor/operator-sidecar:RELEASE.2024-11-12T19-47-18Z localhost:5001/minio/aistor/operator-sidecar:RELEASE.2024-11-12T19-47-18Z
docker push localhost:5001/minio/aistor/operator-sidecar:RELEASE.2024-11-12T19-47-18Z

docker pull quay.io/minio/aistor/prompt:RELEASE.2024-11-12T20-37-35Z
docker tag quay.io/minio/aistor/prompt:RELEASE.2024-11-12T20-37-35Z localhost:5001/minio/aistor/prompt:RELEASE.2024-11-12T20-37-35Z
docker push localhost:5001/minio/aistor/prompt:RELEASE.2024-11-12T20-37-35Z
```

## Step-3

Deploy below crds.yaml to the cluster

`kubectl apply -f crds.yaml`

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  annotations:
    controller-gen.kubebuilder.io/version: v0.16.3
  name: serviceconfigurations.aistor.min.io
spec:
  group: aistor.min.io
  names:
    kind: ServiceConfiguration
    listKind: ServiceConfigurationList
    plural: serviceconfigurations
    shortNames:
    - svccfg
    singular: serviceconfiguration
  scope: Cluster
  versions:
  - additionalPrinterColumns:
    - jsonPath: .metadata.creationTimestamp
      name: Age
      type: date
    name: v1alpha1
    schema:
      openAPIV3Schema:
        properties:
          apiVersion:
            type: string
          kind:
            type: string
          metadata:
            type: object
          spec:
            properties:
              env:
                items:
                  properties:
                    name:
                      type: string
                    value:
                      type: string
                    valueFrom:
                      properties:
                        configMapKeyRef:
                          properties:
                            key:
                              type: string
                            name:
                              default: ""
                              type: string
                            optional:
                              type: boolean
                          required:
                          - key
                          type: object
                          x-kubernetes-map-type: atomic
                        fieldRef:
                          properties:
                            apiVersion:
                              type: string
                            fieldPath:
                              type: string
                          required:
                          - fieldPath
                          type: object
                          x-kubernetes-map-type: atomic
                        resourceFieldRef:
                          properties:
                            containerName:
                              type: string
                            divisor:
                              anyOf:
                              - type: integer
                              - type: string
                              pattern: ^(\+|-)?(([0-9]+(\.[0-9]*)?)|(\.[0-9]+))(([KMGTPE]i)|[numkMGTPE]|([eE](\+|-)?(([0-9]+(\.[0-9]*)?)|(\.[0-9]+))))?$
                              x-kubernetes-int-or-string: true
                            resource:
                              type: string
                          required:
                          - resource
                          type: object
                          x-kubernetes-map-type: atomic
                        secretKeyRef:
                          properties:
                            key:
                              type: string
                            name:
                              default: ""
                              type: string
                            optional:
                              type: boolean
                          required:
                          - key
                          type: object
                          x-kubernetes-map-type: atomic
                      type: object
                  required:
                  - name
                  type: object
                type: array
              image:
                type: string
              imagePullSecret:
                properties:
                  name:
                    default: ""
                    type: string
                type: object
                x-kubernetes-map-type: atomic
            type: object
        type: object
    served: true
    storage: true
    subresources: {}
```

## Step-4

Deploy AIStor using below YAML

`kubectl apply -f aistor.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  labels:
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/audit-version: latest
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
  name: aistor
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: aistor-sa
  namespace: aistor
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    aistor.min.io/authors: MinIO, Inc.
    aistor.min.io/license: Enterprise
    aistor.min.io/support: https://subnet.min.io
    aistor.min.io/version: RELEASE.2024-11-13T09-02-52Z
  name: aistor-role
rules:
- apiGroups:
  - apiextensions.k8s.io
  resources:
  - customresourcedefinitions
  verbs:
  - get
  - update
- apiGroups:
  - ""
  resources:
  - persistentvolumeclaims
  verbs:
  - get
  - update
  - list
- apiGroups:
  - ""
  resources:
  - namespaces
  - nodes
  verbs:
  - get
  - watch
  - list
- apiGroups:
  - ""
  resources:
  - pods
  - services
  - events
  - configmaps
  verbs:
  - get
  - watch
  - create
  - list
  - delete
  - deletecollection
  - update
  - patch
- apiGroups:
  - ""
  resources:
  - secrets
  verbs:
  - get
  - watch
  - create
  - update
  - list
  - delete
  - deletecollection
- apiGroups:
  - ""
  resources:
  - serviceaccounts
  verbs:
  - create
  - delete
  - get
  - list
  - patch
  - update
  - watch
- apiGroups:
  - rbac.authorization.k8s.io
  resources:
  - roles
  - rolebindings
  verbs:
  - create
  - delete
  - get
  - list
  - patch
  - update
  - watch
- apiGroups:
  - rbac.authorization.k8s.io
  resources:
  - clusterrolebindings
  verbs:
  - get
  - create
  - update
- apiGroups:
  - apps
  resources:
  - statefulsets
  - deployments
  - daemonsets
  - deployments/finalizers
  verbs:
  - get
  - create
  - list
  - patch
  - watch
  - update
  - delete
- apiGroups:
  - batch
  resources:
  - jobs
  verbs:
  - get
  - create
  - list
  - patch
  - watch
  - update
  - delete
- apiGroups:
  - certificates.k8s.io
  resources:
  - certificatesigningrequests
  - certificatesigningrequests/approval
  - certificatesigningrequests/status
  verbs:
  - update
  - create
  - get
  - delete
  - list
- apiGroups:
  - certificates.k8s.io
  resourceNames:
  - kubernetes.io/legacy-unknown
  - kubernetes.io/kube-apiserver-client
  - kubernetes.io/kubelet-serving
  - beta.eks.amazonaws.com/app-serving
  resources:
  - signers
  verbs:
  - approve
  - sign
- apiGroups:
  - authentication.k8s.io
  resources:
  - tokenreviews
  verbs:
  - create
- apiGroups:
  - aistor.min.io
  - sts.min.io
  - job.min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - monitoring.coreos.com
  resources:
  - prometheuses
  verbs:
  - '*'
- apiGroups:
  - coordination.k8s.io
  resources:
  - leases
  verbs:
  - get
  - update
  - create
- apiGroups:
  - policy
  resources:
  - poddisruptionbudgets
  verbs:
  - create
  - delete
  - get
  - list
  - patch
  - update
  - deletecollection
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: aistor-sa-role
rules:
- apiGroups:
  - ""
  resources:
  - secrets
  - configmaps
  verbs:
  - get
  - watch
  - create
  - list
  - patch
  - update
  - delete
  - deletecollection
- apiGroups:
  - ""
  resources:
  - namespaces
  - services
  - events
  - resourcequotas
  - nodes
  verbs:
  - get
  - watch
  - create
  - list
  - patch
  - update
  - delete
- apiGroups:
  - ""
  resources:
  - namespaces
  verbs:
  - update
- apiGroups:
  - ""
  resources:
  - pods
  verbs:
  - get
  - watch
  - create
  - list
  - patch
  - delete
  - deletecollection
- apiGroups:
  - ""
  resources:
  - persistentvolumeclaims
  verbs:
  - deletecollection
  - list
  - get
  - watch
  - update
- apiGroups:
  - storage.k8s.io
  resources:
  - storageclasses
  verbs:
  - get
  - watch
  - create
  - list
  - patch
- apiGroups:
  - apps
  resources:
  - statefulsets
  - deployments
  - daemonsets
  verbs:
  - get
  - create
  - list
  - patch
  - watch
  - update
  - delete
- apiGroups:
  - batch
  resources:
  - jobs
  verbs:
  - get
  - create
  - list
  - patch
  - watch
  - update
  - delete
- apiGroups:
  - certificates.k8s.io
  resources:
  - certificatesigningrequests
  - certificatesigningrequests/approval
  - certificatesigningrequests/status
  verbs:
  - update
  - create
  - get
  - delete
  - list
- apiGroups:
  - min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - aistor.min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - sts.min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - directpv.min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - direct.csi.min.io
  resources:
  - '*'
  verbs:
  - '*'
- apiGroups:
  - ""
  resources:
  - persistentvolumes
  verbs:
  - get
  - list
  - watch
  - create
  - delete
- apiGroups:
  - ""
  resources:
  - persistentvolumeclaims
  verbs:
  - get
  - list
  - watch
  - update
- apiGroups:
  - ""
  resources:
  - events
  verbs:
  - create
  - list
  - watch
  - update
  - patch
- apiGroups:
  - snapshot.storage.k8s.io
  resources:
  - volumesnapshots
  verbs:
  - get
  - list
- apiGroups:
  - snapshot.storage.k8s.io
  resources:
  - volumesnapshotcontents
  verbs:
  - get
  - list
- apiGroups:
  - storage.k8s.io
  resources:
  - csinodes
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - storage.k8s.io
  resources:
  - volumeattachments
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - ""
  resources:
  - endpoints
  verbs:
  - get
  - list
  - watch
  - create
  - update
  - delete
- apiGroups:
  - coordination.k8s.io
  resources:
  - leases
  verbs:
  - get
  - list
  - watch
  - create
  - update
  - delete
- apiGroups:
  - apiextensions.k8s.io
  resources:
  - customresourcedefinitions
  verbs:
  - get
  - list
  - watch
  - create
  - update
  - delete
- apiGroups:
  - ""
  resources:
  - pod
  - pods/log
  verbs:
  - get
  - list
  - watch
- apiGroups:
  - ""
  resourceNames:
  - kube-system
  resources:
  - namespaces
  verbs:
  - get
- apiGroups:
  - networking.k8s.io
  resources:
  - ingresses
  verbs:
  - '*'
- apiGroups:
  - rbac.authorization.k8s.io
  resources:
  - clusterrolebindings
  - clusterroles
  verbs:
  - '*'
- apiGroups:
  - ""
  resources:
  - serviceaccounts
  verbs:
  - '*'
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: aistor-sa-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: aistor-sa-role
subjects:
- kind: ServiceAccount
  name: aistor-sa
  namespace: aistor
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: aistor-sa-binding-install
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: aistor-role
subjects:
- kind: ServiceAccount
  name: aistor-sa
  namespace: aistor
---
apiVersion: v1
kind: Service
metadata:
  labels:
    aistor.min.io/name: aistor
  name: aistor
  namespace: aistor
spec:
  ports:
  - name: http
    port: 8444
  - name: control-plane
    port: 7899
    protocol: TCP
  selector:
    aistor.min.io/name: aistor
---
apiVersion: v1
kind: Service
metadata:
  labels:
    aistor.min.io/name: aistor
  name: aistor-hl
  namespace: aistor
spec:
  clusterIP: None
  ports:
  - name: http
    port: 8444
  - name: control-plane
    port: 7899
    protocol: TCP
  selector:
    aistor.min.io/name: aistor
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    aistor.min.io/name: aistor
  name: aistor
  namespace: aistor
spec:
  replicas: 1
  selector:
    matchLabels:
      aistor.min.io/name: aistor
  serviceName: aistor-hl
  template:
    metadata:
      labels:
        aistor.min.io/name: aistor
    spec:
      containers:
      - args:
        - server
        env:
        - name: AISTOR_CONFIG_DIR_PATH
          value: /data/config
        - name: K8S_NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        image: localhost:5001/minio/aistor:RELEASE.2024-11-13T18-25-24Z
        imagePullPolicy: Always
        name: console
        ports:
        - containerPort: 8444
          name: http
        - containerPort: 7899
          name: control-plane
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          runAsGroup: 1000
          runAsNonRoot: true
          runAsUser: 1000
          seccompProfile:
            type: RuntimeDefault
        volumeMounts:
        - mountPath: /data
          name: console-data
      securityContext:
        fsGroup: 1000
        fsGroupChangePolicy: OnRootMismatch
        runAsGroup: 1000
        runAsNonRoot: true
        runAsUser: 1000
      serviceAccountName: aistor-sa
  volumeClaimTemplates:
  - metadata:
      name: console-data
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: catalog
spec:
  image: localhost:5001/minio/aistor/mincat:RELEASE.2024-11-11T00-54-08Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: key-manager
spec:
  image: localhost:5001/minio/aistor/minkms:RELEASE.2024-11-06T15-52-17Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: mc
spec:
  image: localhost:5001/minio/aistor/mc:RELEASE.2024-11-26T00-50-31Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: minio
spec:
  image: localhost:5001/minio/aistor/minio:RELEASE.2024-11-26T00-26-44Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: minwall
spec:
  image: localhost:5001/minio/aistor/minwall:RELEASE.2024-11-01T19-53-30Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: observe
spec:
  image: localhost:5001/minio/aistor/observe:RELEASE.2024-11-09T01-26-45Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: operator
spec:
  image: localhost:5001/minio/aistor/operator:RELEASE.2024-11-13T09-02-52Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: operator-sidecar
spec:
  image: localhost:5001/minio/aistor/operator-sidecar:RELEASE.2024-11-12T19-47-18Z
---
apiVersion: aistor.min.io/v1alpha1
kind: ServiceConfiguration
metadata:
  name: prompt
spec:
  image: localhost:5001/minio/aistor/prompt:RELEASE.2024-11-12T20-37-35Z
```

## Step-5

Wait for AIStor pod to come online and then port forward to access AIStor

`kubectl port-forward -n aistor svc/aistor 8444:8444`

Access AIStor at http://localhost:8444