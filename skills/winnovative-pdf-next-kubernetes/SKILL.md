---
name: winnovative-pdf-next-kubernetes
description: "Deploy Winnovative PDF Next to a Kubernetes cluster: a single Linux container image plus a single standard manifest with a Deployment and a Service, valid for Azure Kubernetes Service (AKS), Amazon EKS and Google Kubernetes Engine (GKE), including resource requests and limits, access to the registry and troubleshooting."
---

# Winnovative PDF Next in Kubernetes clusters

Applications that run in Kubernetes clusters can use the Winnovative PDF Next for .NET library to create PDF documents and to process them.

The namespace is `Winnovative.Pdf.Next`. Install the one NuGet package that matches the target platform, for example
`Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`.

## Image and manifest
Use the Linux ASP.NET Core image described in the `winnovative-pdf-next-docker` and `winnovative-pdf-next-azure` skills. It
has the four HTML to PDF packages, `chmod +x` applied to the runtimes, and port 8080. A new pod can convert as soon
as its first request arrives. Only standard resources appear in the manifest, so AKS, EKS and GKE take the same file
with a different image address:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pdf-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pdf-app
  template:
    metadata:
      labels:
        app: pdf-app
    spec:
      containers:
      - name: pdf-app
        image: myregistry.azurecr.io/pdf-app:1
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            memory: 4Gi
```
Add a `Service` of type `LoadBalancer` that maps port 80 to `targetPort: 8080`. The complete file is in `references/examples.md`.

- Complex documents fit within a memory limit of 4 GiB. Do not request much CPU: system pods already reserve a share
  of the CPU on a node with 2 vCPU, so a pod that requests a full vCPU may find no node to run on.
- Node size: tests run well on 2 vCPUs, production needs 4 vCPUs or more (`Standard_D4s_v3`, `m5.xlarge`, `n2-standard-4`).
- Access to the registry: AKS uses `--attach-acr`. In EKS, managed node groups pull from the ECR repositories that
  belong to the account. In GKE, give the node pool service account the Artifact Registry Reader role.

## Solving common problems
- The pod stays `Pending` and reports `Insufficient cpu`: reduce the CPU request, or add bigger nodes.
- The pod shows `ImagePullBackOff`: the image address is wrong, or access to the registry is missing.
- The pod runs, yet the address refuses connections: the `targetPort` of the Service and the port in `ASPNETCORE_URLS` must be equal.

## Deployment rules
- Keep the license key in a Kubernetes Secret and hand it to the container as an environment variable.
- To scale, run `kubectl scale deployment/pdf-app --replicas=N`. Every pod has a converter of its own.

## Winnovative PDF Next for .NET in Kubernetes

`references/examples.md` holds all 7 samples of this topic in full.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/publish-to-kubernetes.htm

## Rules for all the samples in this skill

- A converter instance serves a single conversion; a second call on it throws, so create a new converter each time.
- Assign the static field `Licensing.LicenseKey` once per process, ahead of any conversion.
- Each conversion method also exists in an asynchronous form, named with the `Async` suffix, that accepts a `CancellationToken`.

## Code you can run

The samples above, in a form that compiles: https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
