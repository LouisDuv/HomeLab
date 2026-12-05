---
name: cicd-pipeline
description: CI/CD Pipeline creation, modification, and pipeline management skill using GitHub Actions and GitLab CI
---

# Core workflow

## Steps
0. Define the stages to applied, default template can be found at `./references/default-stages.json`. Ask the user if he needs additional stages. For the `lint` stage, find tools by using the `./references/pre-commit-config.json`. 
1. Define the output needed to the pipeline. If there is a Dockerfile at the root, then there is an image to be build and push. If there is only a setup.py / pyproject.toml, then a wheel as to be built and pushes.
2. Determine where final artifacts must be pushed : GitHub Package/Container Registry or a private one. Get this information by asking the user. For a private registry, always asked the user for : limited credentials to push and url. Never uses `latest` tag for Docker image.
3. Same case for private artifactories if dependencies must be pulled : ask for credentials. 
4. Validate the existing pipeline and apply the changes.
5. Test the syntax with python3 and yamllint to check the syntax.
6. Never push the changes to the remote repository. 