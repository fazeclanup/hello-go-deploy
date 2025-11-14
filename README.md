hello-go-deploy GitOps (Argo CD + Kustomize)

This repository is bootstrapped as a GitOps repo for a sample "hello" application using Kustomize, ready to be managed by Argo CD.

Contents
- apps/hello-app: Kustomize base and environment overlays
  - base: shared manifests (Deployment, Service; optional Ingress)
  - overlays/dev: development overlay (name prefix, image tag, replicas=1)
  - overlays/prod: production overlay (name prefix, image tag, replicas=3, tighter limits)
- argocd: Argo CD objects to register the app(s)
  - project.yaml: AppProject with optional restrictions
  - app-hello-dev.yaml: Application targeting the dev overlay
  - app-hello-prod.yaml: Application targeting the prod overlay
  - apps/kustomization.yaml: bundle both Applications (and project) for app-of-apps
  - app-of-apps.yaml: optional root Application pointing to argocd/apps

Assumptions and defaults
- Placeholder image: nginx:1.25 (can be swapped to your image later)
- Destination cluster: https://kubernetes.default.svc
- Destination namespace: hello (created automatically by Argo CD via CreateNamespace=true)
- Sync policy: automated with prune and self-heal enabled

Quick start
1) Point Applications to your repo
   - Edit repoURL in the Argo CD Application(s):
     - argocd/app-hello-dev.yaml
     - argocd/app-hello-prod.yaml
     - argocd/app-of-apps.yaml (if you use the app-of-apps pattern)
   - Set repoURL to your Git remote (e.g. https://github.com/your-org/hello-go-deploy.git) and commit/push.

2) Register the app(s) in Argo CD
   Option A: Single app (dev)
   - kubectl apply -n argocd -f argocd/app-hello-dev.yaml

   Option B: Both apps via app-of-apps (also creates the AppProject)
   - kubectl apply -n argocd -f argocd/app-of-apps.yaml

3) Watch sync and health
   - After applying, Argo CD will automatically sync, prune, and self-heal.
   - The app should become Healthy/Synced using the placeholder image.

Changing the image and tag
- The base sets the image to nginx:1.25.
- Overlays override the image tag via the images section in kustomization.yaml.
- To change the image or tag:
  - Edit apps/hello-app/overlays/dev/kustomization.yaml (dev)
  - Edit apps/hello-app/overlays/prod/kustomization.yaml (prod)
  Example:
    images:
      - name: nginx
        newName: your-registry/your-image
        newTag: "2.0.0"
- Commit/push your changes. Argo CD will detect the change and sync the new image.

Scaling and resources
- dev overlay sets replicas to 1.
- prod overlay sets replicas to 3 and tightens resource limits via a patch (apps/hello-app/overlays/prod/patch-resources.yaml).
  Adjust requests/limits as needed for your workloads.

Ingress (optional)
- An example Ingress is provided at apps/hello-app/base/ingress.yaml.
- It is not enabled by default. To enable it, add it to the resources list in apps/hello-app/base/kustomization.yaml (uncomment the line) or reference it from an overlay.
- You may also want to patch the host (hello.local) per environment.

Namespace management
- Destination namespace is set to hello in kustomize and in the Application.
- The Application manifests enable CreateNamespace=true so Argo CD will create the namespace for you.
- If desired, you can also apply the provided namespace manifest manually:
  kubectl apply -f apps/hello-app/namespace.yaml

Local preview with Kustomize
- Build dev overlay: kustomize build apps/hello-app/overlays/dev
- Build prod overlay: kustomize build apps/hello-app/overlays/prod
- Apply locally (not via Argo CD): kubectl apply -k apps/hello-app/overlays/dev

Argo CD sync behavior
- spec.syncPolicy.automated:
  - prune: true (delete resources removed from Git)
  - selfHeal: true (revert out-of-band changes)
- syncOptions:
  - CreateNamespace=true (creates hello if missing)
  - PrunePropagationPolicy=foreground

Follow-ups (optional)
- Integrate SealedSecrets or External Secrets
- Add Argo CD Image Updater for automated image tag bumps
- Expand the app-of-apps for multi-app or multi-team setups

Repository layout
apps/
└── hello-app/
    ├── base/
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   ├── ingress.yaml  (optional)
    │   └── kustomization.yaml
    ├── overlays/
    │   ├── dev/
    │   │   └── kustomization.yaml
    │   └── prod/
    │       ├── kustomization.yaml
    │       └── patch-resources.yaml
    └── namespace.yaml
argocd/
├── project.yaml
├── app-hello-dev.yaml
├── app-hello-prod.yaml
├── app-of-apps.yaml (optional)
└── apps/
    └── kustomization.yaml
