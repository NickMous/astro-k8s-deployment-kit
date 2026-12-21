# Changelog

## 1.3.0 (2026-12-21)

- The base adds a NetworkPolicy, `default-ingress`: only pods in the same
  namespace and Traefik (in `kube-system`) may connect to the namespace's pods.
  A namespace whose pods are reached from elsewhere needs its own extra policy.
- Pods no longer mount a service account token (`automountServiceAccountToken: false`).
- The example production namespace enforces the `restricted` Pod Security
  Standard, which every pod in this kit already meets.

## 1.2.3 (2026-12-21)

- The nginx image is built on nginx unprivileged 1.31 (was 1.30).
- The workflows check out code with `actions/checkout` v7 (was v6).

## 1.2.2 (2026-11-16)

- A published release, or a change to the README, `docs/`, `examples/` or
  `imlostincode.json` on main, asks imlostincode.com to rebuild, so the docs
  there stay current. No changes to the kit itself.

Earlier releases are listed on
[GitHub](https://github.com/NickMous/astro-k8s-deployment-kit/releases).
