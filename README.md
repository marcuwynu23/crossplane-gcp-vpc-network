# crossplane-gcp-vpc-network

This Crossplane project provisions a Google VPC network with a subnet, firewall rules, Cloud Router, and Cloud NAT.

## Architecture

### Flowchart
```mermaid
graph TD
    A[User] -->|kubectl apply claim| B(Crossplane)
    B -->|Reconcile Composite| C[GCP Compute Provider]
    C -->|Auth via ProviderConfig| D{GCP API}
    D -->|Create| E[VPC Network]
    D -->|Create| F[Subnetwork 10.0.0.0/24]
    D -->|Create| G[Firewall allow-ssh]
    D -->|Create| H[Firewall allow-internal]
    D -->|Create| I[Cloud Router]
    D -->|Create| J[Cloud NAT]
    E -->|Readiness| C
    C -->|status| B
    B -->|network, subnet, NAT router| A
```

### Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant X as Crossplane
    participant P as GCP Compute Provider
    participant G as gcloud CLI
    participant API as GCP Cloud API

    U->>G: gcloud auth application-default login
    G-->>U: Authentication Success
    U->>X: kubectl apply -f claim.yaml
    X->>P: Create Composite (XRD + Composition)
    P->>API: Authenticate using ProviderConfig secret
    P->>API: Create VPC Network + Subnet + Firewalls + Router + Cloud NAT
    API-->>P: Network Provisioned
    P-->>X: Network Ready (status.atProvider)
    X-->>U: Outputs (Network, Subnet, NAT Router)
```

## Network Specifications
- **Network**: A custom VPC network with `auto_create_subnetworks` disabled and configurable `routing_mode` (`REGIONAL` by default).
- **Subnet**: Primary range `10.0.0.0/24` with `private_ip_google_access` enabled.
- **Firewall `allow-ssh`**: INGRESS TCP/22 from the configured `sshSourceRanges` to instances tagged with `sshTargetTags`.
- **Firewall `allow-internal`**: INGRESS TCP + UDP (0-65535) and ICMP from the subnet CIDR, permitting east-west traffic inside the VPC.
- **Cloud Router**: Regional router attached to the network (free tier: no charge for routers).
- **Cloud NAT**: `AUTO_ONLY` IP allocation over all subnetworks and all IP ranges (`ALL_SUBNETWORKS_ALL_IP_RANGES`).
- **Location**: Restricted to `us-west1`, `us-central1`, or `us-east1` (GCP Always Free Tier regions).
- **Naming**: Resource names are derived deterministically from the claim as `<claim-namespace>-<claim-name>-<base>` (e.g. claim `prod` in namespace `default` with base `my-vpc-network` creates network `default-prod-my-vpc-network`). This guarantees unique, re-adoptable resource names.

## GCP Free Tier Limits (Always Free)
To stay within the free tier, ensure your usage does not exceed:
- **Networking**: 1 GB of egress per month (not metered when data is transferred within the free-tier regions).
- **Cloud NAT**: No charge for the Cloud NAT gateway itself; you pay for egress data and external IPs only.
- **VPC / Subnet / Firewall / Cloud Router**: No recurring charge for these resources.

## Prerequisites
1.  **A Kubernetes cluster** with **Crossplane** installed.
    ```bash
    # Add the Crossplane Helm repository
    helm repo add crossplane-stable https://charts.crossplane.io/stable
    helm repo update

    # Install Crossplane
    helm install crossplane crossplane-stable/crossplane --namespace crossplane-system --create-namespace
    ```
2.  **kubectl** [configured](https://kubernetes.io/docs/tasks/tools/) to talk to your cluster.
3.  **Google Cloud SDK**: [Installed and initialized](https://cloud.google.com/sdk/docs/install).
4.  **A GCP service account** with the `roles/compute.networkAdmin` role and a JSON key.

## Setup & Deployment

1.  **Authenticate Locally** (only needed to generate a service account key):
    ```bash
    gcloud auth application-default login
    gcloud config set project your-project-id
    ```

2.  **Create the GCP credentials secret** in the cluster:
    ```bash
    # Base64-encode your service account JSON key
    CREDS=$(base64 -w0 /path/to/service-account-key.json)

    # Create the secret consumed by the ProviderConfig
    kubectl create secret generic gcp-creds \
      --namespace crossplane-system \
      --from-literal=creds="$CREDS"
    ```
    > Alternatively, edit `provider/credentials-secret.yaml` with the base64-encoded key and run `kubectl apply -f provider/credentials-secret.yaml`.

3.  **Install the GCP Compute Provider**:
    ```bash
    kubectl apply -f provider/provider.yaml

    # Wait until the provider is healthy
    kubectl wait --for=condition=Healthy provider/upbound-provider-gcp-compute --timeout=300s
    ```

4.  **Configure the ProviderConfig**:
    Edit `provider/provider-config.yaml` and set your `projectID`, then apply:
    ```bash
    kubectl apply -f provider/provider-config.yaml
    ```

5.  **Deploy the Composition** (XRD + Composition):
    ```bash
    kubectl apply -f composition/xrd.yaml
    kubectl apply -f composition/composition.yaml
    ```

6.  **Create a claim** (this creates the network):
    ```yaml
    apiVersion: compute.gcp.example.org/v1alpha1
    kind: VpcNetworkClaim
    metadata:
      name: my-vpc
      namespace: default
    spec:
      projectId: your-project-id
      region: us-central1
      networkName: my-vpc-network
      routingMode: REGIONAL
      subnetName: my-subnet
      ipCidrRange: 10.0.0.0/24
      privateIpGoogleAccess: true
      sshSourceRanges: ["0.0.0.0/0"]
      sshTargetTags: ["ssh"]
    ```
    > Edit `composition/claim.yaml` first and replace the `PROJECT_ID`, `REGION`,
    > `NETWORK_NAME`, `SUBNET_NAME`, `CLAIM_NAME`, and `CLAIM_NAMESPACE`
    > placeholders (or use the example above), then apply it:
    ```bash
    kubectl apply -f composition/claim.yaml
    ```

7.  **Outputs**:
    Wait for the claim to become `Ready` and read the outputs from the claim status:
    ```bash
    kubectl wait --for=condition=Ready \
      vpcnetworkclaims.compute.gcp.example.org/my-vpc \
      --namespace default --timeout=300s

    kubectl get vpcnetworkclaims.compute.gcp.example.org/my-vpc \
      --namespace default \
      -o jsonpath='Network: {.status.networkName}{"\n"}Subnet: {.status.subnetName}{"\n"}Subnet CIDR: {.status.subnetIpCidr}{"\n"}NAT Router: {.status.natRouterName}{"\n"}'
    ```

### Alternative: Direct Managed Resource

Prefer not to use Compositions? Apply the managed resources directly (no XRD/Composition needed):

```bash
kubectl apply -f examples/network.yaml   # edit it first (project + unique names)
```

## Usage as a Composition

Reference this project as a Crossplane Composition in your own cluster. Since this repo ships the XRD and Composition, any cluster where the GCP Compute provider is installed can consume the claim directly:

```yaml
apiVersion: compute.gcp.example.org/v1alpha1
kind: VpcNetworkClaim
metadata:
  name: shared
  namespace: platform
spec:
  projectId: my-project-id
  region: us-central1
  networkName: my-vpc-network
```

Then reference the created network from other workloads, for example by reading the claim status:

```bash
kubectl get vpcnetworkclaims.compute.gcp.example.org/shared \
  --namespace platform \
  -o jsonpath='{.status.networkSelfLink}'
```

Or pass the network self-link to an application as an environment variable (e.g. using a tool like [external-secrets](https://external-secrets.io) or a Kubernetes controller that syncs claim statuses into ConfigMaps/Secrets).

## Parameters

| Parameter | Description | Type | Default |
|-----------|-------------|------|---------|
| `projectId` | GCP project ID | `string` | (required) |
| `region` | GCP region (free tier: us-west1, us-central1, us-east1) | `string` | `"us-central1"` |
| `networkName` | Base name of the network (final name: `<namespace>-<claim-name>-<network-name>`) | `string` | `"my-vpc-network"` |
| `routingMode` | Network routing mode | `string` | `"REGIONAL"` |
| `subnetName` | Base name of the subnet (final name: `<namespace>-<claim-name>-<subnet-name>`) | `string` | `"my-subnet"` |
| `ipCidrRange` | Primary IP CIDR range of the subnet | `string` | `"10.0.0.0/24"` |
| `privateIpGoogleAccess` | Enables private Google access on the subnet | `boolean` | `true` |
| `sshSourceRanges` | Source IP ranges allowed to reach SSH (TCP/22) | `array` | `["0.0.0.0/0"]` |
| `sshTargetTags` | Instance tags the `allow-ssh` firewall applies to | `array` | `["ssh"]` |

## Outputs

| Output | Description |
|--------|-------------|
| `networkName` | Name of the created VPC network |
| `networkSelfLink` | URI of the created VPC network |
| `subnetName` | Name of the created subnet |
| `subnetIpCidr` | IP CIDR range of the created subnet |
| `natRouterName` | Name of the created Cloud Router |

## Resources Created

- `Provider` – `upbound/provider-gcp-compute` Crossplane provider package
- `ProviderConfig` – `gcp-provider-config` (GCP credentials + project)
- `CompositeResourceDefinition` – `vpcnetworks.compute.gcp.example.org`
- `Composition` – `vpcnetworks.compute.gcp.example.org`
- `Network` – `compute.gcp.upbound.io/v1beta1` managed resource (VPC network)
- `Subnetwork` – `compute.gcp.upbound.io/v1beta2` managed resource (10.0.0.0/24)
- `Firewall` – `compute.gcp.upbound.io/v1beta2` managed resource (allow-ssh)
- `Firewall` – `compute.gcp.upbound.io/v1beta2` managed resource (allow-internal)
- `Router` – `compute.gcp.upbound.io/v1beta2` managed resource (Cloud Router)
- `RouterNAT` – `compute.gcp.upbound.io/v1beta2` managed resource (Cloud NAT)

## CI/CD Setup (GitHub Actions)

### Prerequisites
1.  **Install Crossplane** on a cluster reachable from GitHub Actions.
2.  **Create a GCP service account** with `roles/compute.networkAdmin` and generate a JSON key:
    - GCP Console → IAM & Admin → Service Accounts → Create Service Account
    - Grant `Compute Network Admin` (or `roles/compute.networkAdmin`)
    - Keys → Add Key → Create New Key → JSON
    - Copy the entire JSON file contents

3.  **Add GitHub secrets**:

    | Secret Name | Value |
    |---|---|
    | `GCP_SA_KEY` | Full JSON key from step 2 |
    | `KUBECONFIG` | Base64-encoded kubeconfig of the Crossplane cluster (`kubectl config view --minify --raw \| base64 -w0`) |

4.  **Run the workflow**:
    - **Apply**: Go to Actions → **CD - GCP VPC Network (Apply)** → fill in all inputs
    - **Destroy**: Go to Actions → **CD - GCP VPC Network (Destroy)** → fill in the claim name/namespace

## Destroy

To delete the VPC network and all associated resources:

```bash
# Delete the claim -> deletes the composite, NAT, router, firewalls, subnet, and network
kubectl delete vpcnetworkclaims.compute.gcp.example.org/my-vpc \
  --namespace default

# Optional: uninstall the provider and its credentials
kubectl delete -f provider/provider.yaml
kubectl delete -f provider/provider-config.yaml
kubectl delete secret gcp-creds --namespace crossplane-system
```