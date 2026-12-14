# secure_boot

Enroll the key that signs the DRBD kernel module on nodes with Secure Boot.

With Secure Boot enabled, the kernel loads only modules signed with a key it trusts.
The kernel trusts a key after you enroll its certificate as a Machine Owner Key (MOK) and confirm the enrollment on the console of the node during boot.
This role enrolls the key before `drbd_install` installs DRBD, so the module loads on the first try.

The `linbit.drbd.drbd_install` role runs it before every install, and an enrolled certificate makes it a no-op.

## How it works

1. The role reads the `SecureBoot` EFI variable. If Secure Boot is disabled, the role makes no changes and does not install `mokutil`.
1. It picks the certificate that signs the module:
   - For the prebuilt packages, `kmod-drbd` on the Red Hat OS family, `drbd-kmp` on the SUSE OS family and `drbd-module-<kernel>` on Debian and Ubuntu, the LINBIT certificate, which the role ships and copies to `/etc/pki/linbit/linbit-module-signing.der`.
   - With `secure_boot_dkms`, the key DKMS signs its modules with: `/var/lib/shim-signed/mok/MOK.der` on Ubuntu and `/var/lib/dkms/mok.pub` elsewhere. The role creates the key pair when either file is missing, so DKMS signs the module with it, and keeps an existing pair.
1. It checks the certificate with `mokutil --test-key`. If the certificate is enrolled, the role continues.
1. It queues a certificate that is not enrolled with `secure_boot_mok_password` and fails with "queued for enrollment".

Then confirm the enrollment:

1. Reboot the node.
   On its console, press a key within 60 seconds, the default timeout, select "Enroll MOK", "Continue", and "Yes", enter the password, and select "Reboot".
   The default password is `linbit`.
1. Run the playbook again.
   The role finds the enrolled certificate and continues.

> [!TIP]
> In brand new cluster deployments, you can usually get away with rebooting all nodes at once.
> Set `secure_boot_mok_timeout: -1` in the inventory before the first run, so that each prompt waits with no time limit.
> If the first run already queued the keys, set the timeout on the nodes directly:
>
> ```bash
> ansible all -i inventory.yaml -m ansible.builtin.command -a 'mokutil --timeout -1' --become
> ```
>
> Then reboot every node from the control node:
>
> ```bash
> ansible all -i inventory.yaml -m ansible.builtin.reboot -a reboot_timeout=3600 --become
> ```
>
> While the command runs, confirm the enrollment on each console at your own pace.
> The command returns once every node is back.
>
> In a cluster that already runs DRBD resources, reboot one node at a time instead:
>
> ```bash
> ansible all -i inventory.yaml -m ansible.builtin.reboot -f 1 -a reboot_timeout=1800 --become
> ```
>
> With `-f 1`, Ansible waits until each node responds over SSH again before it reboots the next one.
> In a LINSTOR cluster deployed with the `linbit.linstor` collection, DRBD runs on the satellites, so name the `linstor_satellites` group instead of `all`.

> [!IMPORTANT]
> If you do not press a key within the timeout, 60 seconds by default, the boot process drops the enrollment request.
> To allow more time, set `secure_boot_mok_timeout` in the inventory to a higher value, or to `-1` for no limit.
> Run the playbook again to queue the certificate.
> Then reboot the node and confirm the enrollment.

The role does not reboot the nodes.
One enrollment per node covers every later module package and kernel update, and with DKMS every module DKMS builds on the node, such as ZFS.

## Requirements

- A node booted through UEFI with shim, which provides the MOK manager.
- `openssl` on the node, to create the DKMS key.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `secure_boot_mok_password` | `linbit` | One-time password to enter on the console to confirm the enrollment. An empty value prevents the role from queueing the request |
| `secure_boot_mok_timeout` | `60` | Time in seconds that the console prompt waits for a key press at the next boot, up to 32767 seconds. Set to `-1` for no time limit |
| `secure_boot_dkms` | `false` | Enroll the key DKMS signs its modules with instead of the LINBIT certificate |
| `secure_boot_enroll` | `true` | Set to `false` to skip the role entirely, also where another role calls it, such as `drbd_install`, for nodes whose module signing key you manage yourself |

The default password is simple on purpose, because someone still has to confirm the enrollment by hand on the keyboard of the node, or through a remote KVM console.
You can set a complex password or manage it with Ansible Vault, but for a key that a person enrolls at the console, that is likely overkill.

## Example playbook

```yaml
- name: Enroll the DRBD module signing key
  hosts: all
  become: true
  tasks:
    - name: Enroll the DRBD module signing key
      ansible.builtin.import_role:
        name: linbit.drbd.secure_boot
      vars:
        secure_boot_dkms: true
        secure_boot_mok_password: "{{ vault_mok_password }}"
```

When you run the role on its own, set `secure_boot_dkms` to match how DRBD gets installed afterward.
Set it to `true` for `drbd-dkms`, which `drbd_install` uses by default on Debian, Ubuntu, Oracle Linux 9 and later, and Proxmox VE.

## License

MIT
