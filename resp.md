# Homework 10 — Kubernetes and Model Serving

## 1. Local container schema

The conversion probability is **0.770**. Running the lead from
`q6_test.py` through the Homework 5 prediction function returned
`0.769799` for `conversion_probability` and `true` for `conversion`.

## 2. Environment check

```console
$ kind --version
kind version 0.29.0
$ kubectl version --client
Client Version: v1.33.3
Kustomize Version: v5.6.0
```

## 3. Kubernetes primitives

A **Pod** is the smallest unit Kubernetes deploys and manages.
It runs one or more containers on a node.

## 4. Default service type

The default `kubernetes` Service uses **ClusterIP**, which gives it
an IP address reachable from within the cluster.

## 5. Load the local image

**`kind load docker-image`** makes the locally built image available
to the nodes in the named cluster.

```bash
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

## 6. Deploy the API

[deployment.yaml](deployment.yaml) declares container port **9696**.
The readiness probe also checks `/health` on that port.

## 7. Expose the deployment

The selector **`app: subscription`** in [service.yaml](service.yaml)
matches the label on the Pods created by the Deployment.
The Service forwards traffic from port 80 to port 9696 on those Pods.

## 8. Autoscaling

[hpa.yaml](hpa.yaml) sets **`maxReplicas: 3`**, so the autoscaler can
scale the Deployment up to three replicas.
