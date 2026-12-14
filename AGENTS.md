# AGENTS.md

`linbit.drbd` installs the DRBD kernel module and userspace packages.
The `secure_boot` role enrolls the key that signs the DRBD module on nodes with Secure Boot.
`ktls_init` prepares DRBD nodes for TLS on the TCP transport.

> [!IMPORTANT]
> With UEFI Secure Boot enabled, the kernel loads the DRBD module only if its signing key is enrolled as a Machine Owner Key (MOK).
> Otherwise, it rejects the module with `Key was rejected by service`.
> Enrolling the key requires a reboot and confirmation by a person at the console of the node, so the process cannot be fully automated.
> The `secure_boot` role queues the key and stops until someone completes the enrollment.

## Dependencies

It depends on `linbit.common` for the `is_pve`, `is_uek` and `dkms_kernel_headers` filters, and on no roles of other LINBIT collections.
`linbit.linstor.satellite_install` depends on it, and `linbit.drbd_reactor.reactor_install` includes it when `reactor_install_drbd` is set.

## Roles

### `drbd_install`

- After the install it runs `dkms autoinstall` when `dkms status` shows no module, because the RPM scriptlets swallow build errors.
- When the DKMS build fails on the Red Hat family, the role fails and shows the tail of `make.log`. On the Debian family, it installs `coccinelle` and reruns the install, so DKMS generates the compatibility patch with a local `spatch`.
- Coccinelle 1.3 (Debian 13, Ubuntu 26.04) builds DRBD. Coccinelle 1.1.1 (Debian 12, Ubuntu 22.04 and 24.04) might not.

### `secure_boot`

- `drbd_install` includes it before every install through `tasks/secure-boot.yml`. Callers can also use `tasks_from` to run that file before deploying.
- LINBIT signs the prebuilt module packages with the key of the certificate in `files/`.
- For DKMS the role creates the key at the path that DKMS signs with on each distribution, `/var/lib/shim-signed/mok/` on Ubuntu and `/var/lib/dkms/` elsewhere, with the CodeSigning extended key usage that newer kernels require.
- The enrollment needs a confirmation on the console during the next boot, so the role fails after queueing and never reboots.

### `ktls_init`

- It generates the CA and node certificates on the control node with `openssl`, as `linbit.linstor.ssl_init` does, and the CA key never leaves the control node.
- `ktls-utils` 1.3.0 and newer read `/etc/tlshd/config`, older versions only `/etc/tlshd.conf`, which wins when both exist. The role picks the file from `package_facts` and removes the other.
- `ktls-utils` 0.9 (Ubuntu 24.04) ignores `x509.truststore`, so for versions older than 0.10 on the Debian OS family the role also adds the CA to the system truststore.

## Conventions

- **File naming**: Ansible filenames use dashes (`vars/ubuntu-24.yml`). Underscores only for role names, variable names, and files Ansible requires by name (`tasks/main.yml`, `defaults/main.yml`, `vars/main.yml`, `handlers/main.yml`).
- **Documentation style**: no em dashes. Use `:` between label and description in lists, and `,` or `.` in prose. Write one sentence per line in README prose paragraphs.
- **Admonitions**: READMEs use GitHub alerts (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`).
- **Option references**: role argument specs and plugin docs name an option of the same role or plugin as `O(name)`, never `C(name)`. The antsibull-docs CI job fails on `C()` for a role's own option.
- **README examples**: use `hosts: all` as the placeholder.
- **Handlers**: set `listen: snake_case_name` and notify that key. The handler `name:` is prose.
- **Tags**: a single tag stays inline (`tags: linstor`). Multiple tags use a YAML list.
- **Network retry**: package installs, including RPMs from a URL, use `register: <name>`, `until: <name> is succeeded` and `retries: 3`. Fetches (`get_url`, `uri`, `apt: deb: <URL>`, modules that call LINBIT, Galaxy or GitHub) use the same three keys and add `delay: 10`. `retries` and `delay` do nothing without `until`.
- **Firewall zones**: every role that opens ports takes a `<role>_firewalld_zone` (empty uses the default zone). UFW ignores it.
- **Changelog**: each user-visible change gets an [antsibull-changelog](https://github.com/ansible-community/antsibull-changelog) fragment in `changelogs/fragments/`. Commits are merged without squashing, so each commit stands alone and carries its own fragment.

## SPDX headers

Every file starts with `# SPDX-License-Identifier: MIT`, or `{# SPDX-License-Identifier: MIT #}` in a Jinja template.
`changelogs/changelog.yaml` is generated and has no header.
Any `plugins/` folder other than `modules/` and `module_utils/` must be GPL-3.0-or-later, as in `linbit.linstor`.

## Dependency floors

- `requires_ansible: '>=2.16.0'` is a hard floor.
- This collection requires community.general `'>=11.0.0'` in `galaxy.yml`. community.general 11 requires ansible-core 2.16, so do not lower `requires_ansible`.
- Upper bounds belong in a consumer's `requirements.yml`, never in `galaxy.yml`. community.general 12 requires ansible-core 2.17, which drops Python 3.6 managed nodes (RHEL 8 era).
- CI runs `ansible-test sanity` on ansible-core 2.16, 2.20 and 2.22.

## EL 8 managed nodes

If any host in the inventory runs EL 8, use ansible-core 2.16 on the control node.
You can install it in a Python virtual environment, for example:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install 'ansible-core>=2.16,<2.17'
```

ansible-core 2.17 and later require Python 3.7 or later on managed nodes.
EL 8 runs Ansible modules with Python 3.6, the only Python version there with dnf bindings.
A newer Python interpreter on the node does not work around this requirement.

- Install the `ansible-core` package, not `ansible`. The Ansible 9 package bundles community.general 8, which is below this collection's minimum version.
- Keep community.general below version 12. Version 12 requires ansible-core 2.17.

## SUSE

- Role `meta/main.yml` lists SUSE as `SLES` `"16"`, with a comment that it covers openSUSE Leap 16. ansible-lint `schema[meta]` rejects `opensuse` versions newer than `15.5`.

## Related LINBIT collections

| Collection | Source |
|---|---|
| `linbit.common` | [LINBIT/ansible-common-collection](https://github.com/LINBIT/ansible-common-collection) |
| `linbit.drbd` | [LINBIT/ansible-drbd-collection](https://github.com/LINBIT/ansible-drbd-collection) |
| `linbit.drbd_reactor` | [LINBIT/ansible-drbd_reactor-collection](https://github.com/LINBIT/ansible-drbd_reactor-collection) |
| `linbit.linstor` | [LINBIT/ansible-linstor-collection](https://github.com/LINBIT/ansible-linstor-collection) |

### LINBIT collection dependencies

- `linbit.common`
