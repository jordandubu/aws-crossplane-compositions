# AWS Crossplane Compositions

A curated catalog of reusable Crossplane compositions for provisioning AWS infrastructure. Each composition bundles an XRD, the corresponding Composition, optional functions, and ready-to-run claim examples so platform teams can offer safe abstractions to their internal users. Maintained by the [Cyberhop](https://cyberhop.fr) team.

## Repository Layout

- `compositions/` – production-ready compositions grouped by domain (networking, compute, data, etc.).
  - `networking/vpc-standard/` – baseline VPC abstraction with sample sandbox claim.
- `devbox.json` / `devbox.lock` – optional development shell powered by Jetpack Devbox.

## Getting Started

1. Install Crossplane in your Kubernetes cluster and configure AWS providers with the necessary credentials.
2. From a composition directory, apply the functions (if any), XRD, and Composition manifests.
3. Apply one of the provided claim examples or craft your own to provision infrastructure.
4. Monitor the Composite Resource (`kubectl get <xr-kind> <name> -o yaml`) to verify readiness and troubleshoot issues.

## Adding New Compositions

1. Create a directory under `compositions/<domain>/<composition-name>/` (e.g. `compositions/data/rds-ha/`).
2. Include at minimum:
   - `xrd.yaml` – defines the claim schema.
   - `composition.yaml` – renders AWS managed resources.
   - `README.md` – usage instructions, parameters, and cleanup guidance.
   - Optional supporting files such as `functions.yaml`, policy manifests, and sample claims.
3. Keep manifests parameterized and cluster-agnostic so other users can safely adapt them.
4. Document assumptions (regions, tagging strategy, dependencies) in the directory README.

## Security & Secrets

- Do **not** commit real AWS account numbers, IAM ARNs, kubeconfigs, or access keys.
- Sanitize sample claim values so they reference placeholder domains, subnets, and secrets.
- Store any environment-specific details outside the repository or in private overlays.
- Use the provided `.gitignore` to avoid accidentally tracking credentials or build artifacts.

## Contributing

Contributions are welcome—open an issue or submit a pull request with your composition or improvements. Please include tests or validation steps (e.g., `kubectl` commands or Crossplane `kubectl xpkg` workflows) whenever possible and follow the `compositions/<domain>/<name>/` structure so the catalog stays easy to navigate.
