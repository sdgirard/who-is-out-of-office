# Homelab fork of Who's OOO

Fork of [igornast/who-is-out-of-office](https://github.com/igornast/who-is-out-of-office)
(AGPL-3.0). Upstream publishes no container images, so this fork builds them and
pushes them to the homelab Harbor. Deployed by `homelab-k8s/apps/whoisooo`.

## Branches

- `main`: upstream `main` plus fork-only files (`.github/workflows/harbor.yml`,
  this file). Sync with upstream by merging `upstream/main`; nothing else in
  upstream's files changes here, so merges stay conflict-free.
- Feature branches meant for upstream pull requests start from
  `upstream/main`, never from this `main`, so fork-only files stay out of them.

```bash
git remote add upstream https://github.com/igornast/who-is-out-of-office.git
git fetch upstream --tags
git merge upstream/main        # sync main, then push: CI publishes new images
git push origin --tags         # push upstream release tags to build x.y.z images
```

## Images

| Image | Built from | Runs |
| --- | --- | --- |
| `docker.thecameraeye.ca/inhouse/whoisooo/php` | `docker/php/Dockerfile`, target `prod` | php-fpm (`start-fpm`) and the worker (`start-worker ...`) |
| `docker.thecameraeye.ca/inhouse/whoisooo/nginx` | `docker/nginx/Dockerfile`, target `prod` | nginx on port 80, `PHP_HOST` = php-fpm host |

Tags: `sha-<short>` on every build, `latest` on `main`, `x.y.z` / `x.y` on a
`v*` tag. Deploy both images at the same tag.

CI needs repository secrets `HARBOR_ROBOT_USERNAME` / `HARBOR_ROBOT_TOKEN` (Harbor
robot account with push to `inhouse`); variable `HARBOR_REGISTRY` optional.
