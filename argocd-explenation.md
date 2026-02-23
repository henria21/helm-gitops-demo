# ArgoCD Internal Mechanics: GitHub, Helm, and Reconciliation

ArgoCD is a declarative, GitOps-based Continuous Delivery tool for Kubernetes. It functions by ensuring that the "Live State" of a cluster always matches the "Desired State" defined in a version control system.

## 1. How ArgoCD Connects to GitHub

ArgoCD acts as a pull-based controller that monitors your "source of truth" in Git.

* **Connection Methods**: You can connect GitHub repositories via HTTPS (using a Personal Access Token) or SSH (using private keys). For enterprise environments, ArgoCD also supports GitHub App authentication, which offers more granular permissions and automated token rotation.
* **Credential Storage**: Credentials are stored securely as Kubernetes Secrets within the argocd namespace. These secrets are often labeled so the ArgoCD API server can automatically associate them with specific repository URLs.
* **Polling vs. Webhooks**: By default, ArgoCD polls GitHub every 3 minutes to check for changes. To achieve near-instant deployments, you can configure a GitHub Webhook that sends a "push" event to ArgoCD’s /api/webhook endpoint, triggering an immediate refresh.

## 2. How Helm Rendering Works

Unlike traditional CI/CD pipelines that run `helm install`, ArgoCD treats Helm strictly as a **templating engine** to maintain its "neutrality" toward manifest generators.

* **Template Execution**: The [ArgoCD Repo Server](https://argo-cd.readthedocs.io) fetches the chart and runs `helm template` in the background. It injects your specified `values.yaml` or inline parameter overrides into the templates.
* ****Static Manifest Generation**: The output of this rendering process is a set of standard, static Kubernetes YAML manifests. ArgoCD then applies these manifests using `kubectl`.
* ****Limitations**: Since ArgoCD bypasses the Helm release lifecycle, you will not see these applications if you run helm list on your terminal; they are managed entirely by ArgoCD as native Kubernetes objects.

## 3. How Reconciliation Works

Reconciliation is the core loop that ensures the "Live State" (what is running in the cluster) matches the "Desired State" (what is in GitHub).

* **Connection Methods**: The Loop: The `argocd-application-controller` continuously compares the generated manifests from Git against the live resources in the cluster.
* **Status Detection**:
* Synced: Live state matches Git.
* OutOfSync: A difference is detected (e.g., someone changed a replica count manually via kubectl).
* **Action (Syncing)**:
* Manual: An operator must click "Sync" in the UI to apply the Git version.
* Automated: If Self-Healing and Auto-Sync are enabled, ArgoCD will automatically overwrite any manual cluster changes with the configuration from Git, effectively "correcting" the drift.
