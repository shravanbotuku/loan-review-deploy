# loan-review-deploy

> Work in progress. Nothing here has been deployed or measured yet.

Deployment settings for the three services of the synthetic `loan-review` application: `api`,
`decision-engine` and `audit`. The service repos hold only code; this repo holds how each one runs.

Each folder has `values-dev.yaml`, `values-qa.yaml` and `values-prod.yaml` for the golden-path chart
`charts/app` in `eks-platform-gitops`. The platform sets the service name, team, exposure and ingress
itself from the tenant file, so these files cannot change them.

| Environment | Reaches it by |
|---|---|
| dev | merge to `main` of a service repo builds and pushes the image to ECR; a reviewed pull request here sets its digest |
| qa | a pre-release of the service |
| prod | a release of the service, reviewed through CODEOWNERS |

Images are built once and the same digest is promoted. CI in each service repo pushes the image to ECR as
`git-<commit sha>`, but it does not write to this repo: the digest is set by hand in a reviewed pull request. No digest is
set yet and nothing has been deployed to a cluster. The values hold the image name only (the platform adds the
registry address at deploy time) and a placeholder tag.
