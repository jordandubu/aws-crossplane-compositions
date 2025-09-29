# Baseline VPC Composition

This directory contains a reusable Crossplane XRD and Composition that model a sandbox-friendly VPC in AWS. The resources are intended as a starting point for internal networking needs (VPC, subnets, route tables, security groups) and can be cloned or extended for other network topologies.

## Contents

- `xrd.yaml` – defines the `VPC` composite resource schema exposed to application teams.
- `composition.yaml` – provisions the managed AWS networking resources and patches them from claim parameters.
- `functions.yaml` – optional Crossplane functions required by the composition (auto-ready, patch-and-transform).
- `claim-sandbox.yaml` – example claim that provisions a VPC using the composition.

## Usage

```bash
kubectl apply -f functions.yaml        # install required Crossplane functions
kubectl apply -f xrd.yaml              # register the VPC composite resource definition
kubectl apply -f composition.yaml      # configure how claims are rendered into AWS resources
kubectl apply -f claim-sandbox.yaml    # provision the sample sandbox VPC
```

Track the composite resource to confirm readiness:

```bash
kubectl -n crossplane-system get vpc sandbox-internal-vpc -o yaml
```

## Parameters

- `vpcCidr` – `/16` CIDR block for the VPC.
- `region` – AWS region where resources are created.
- `availabilityZone` – AZ suffix (single-AZ bootstrap target).
- `environment` – used for tagging and scoping selectors.
- `publicSubnetCidrs` / `privateSubnetCidrs` – public/private subnet ranges per AZ.
- `clusterDiscoveryName` – value placed on Kubernetes discovery tags (`kubernetes.io/cluster/<name>`).

## Connection Secrets

The composition writes a connection Secret for each claim (`spec.writeConnectionSecretToRef`).
Secrets are emitted in `crossplane-system` and expose the following keys:

- `vpcId`
- `publicSubnetIds` – JSON array
- `privateSubnetIds` – JSON array
- `securityGroupIds` – JSON array

## Cleanup

Remove the claim to tear down managed resources:

```bash
kubectl delete -f claim-sandbox.yaml
```

Once the AWS resources are reclaimed, you can optionally remove the composition and XRD:

```bash
kubectl delete -f composition.yaml
kubectl delete -f xrd.yaml
```
