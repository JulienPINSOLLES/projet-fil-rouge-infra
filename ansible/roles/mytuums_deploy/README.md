mytuums_deploy
==============

Purpose
-------

Deploy the application stack on `srv-app` from immutable CI-built container images.
This role does not build the application on the host.

Flow
----

1. Copy `docker-compose.deploy.yml` to `/home/app_ops/mytuums/docker-compose.yml`.
2. Render `/home/app_ops/mytuums/.env.prod` from Vault-backed values.
3. Optionally log in to the container registry.
4. Pull `web` and `backend` images for the exact deploy tag.
5. Start the stack with `docker compose up -d --no-build`.
6. Run `npm run db:push` inside the backend container.

Required Variables
------------------

- `deploy_image_tag`: exact immutable image tag to deploy, typically a Git commit SHA.

Optional Variables
------------------

- `deploy_registry_image`: registry/image prefix. Defaults to `CI_REGISTRY_IMAGE` from the invoking environment, then `registry_prefix`.
- `deploy_registry_server`: registry host for `docker login`.
- `deploy_registry_user`: registry username.
- `deploy_registry_password`: registry password or deploy token.

Registry Credentials
--------------------

If `srv-app` must pull from a private registry during a manual Ansible run, provide one of these:

- Vault variables: `vault_container_registry_server`, `vault_container_registry_user`, `vault_container_registry_password`
- Environment variables on the control machine: `CI_REGISTRY`, `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD`

Example
-------

```bash
LC_ALL=C.UTF-8 ansible-playbook site.yml \
  --limit srv-app \
  --vault-password-file inventory/.ansible_vault_pass \
  -e deploy_image_tag=<commit_sha>
```
