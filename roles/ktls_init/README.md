# ktls_init

Prepare DRBD&reg; nodes to encrypt replication traffic with TLS.
DRBD encrypts the data in the kernel with kTLS and leaves the TLS handshake to the `tlshd` daemon from `ktls-utils`.

The role does the following on every node:

1. Loads the `tls` kernel module and loads it at boot through `/etc/modules-load.d/tls.conf`
1. Installs `ktls-utils` from the configured repositories
1. Installs a CA certificate, the node certificate and the node key in `/etc/tlshd.d/`
1. Writes the `tlshd` configuration, then enables and starts `tlshd.service`

The role only prepares the nodes.
To turn TLS on for a resource, see [Turning TLS on](#turning-tls-on).

> [!WARNING]
> TLS encrypts all DRBD network traffic, including replication writes, resyncs and the reads and writes of diskless clients.
> This costs CPU time, lowers throughput and reduces IOPS.
> Enable it only when necessary.
> Toggling TLS on an existing resource currently requires a manual reconnect of all its connections: run `drbdadm disconnect <resource>` on every node that holds the resource, then `linstor node reconnect` for those nodes.

## Requirements

- DRBD 9.2.6 or newer, the first release with TLS for the TCP transport.
- `openssl` on the control node, unless you bring your own certificates.
- A kernel with the `tls` module, built in or loadable. Some cloud image kernels leave it out, such as the `kernel-default-base` kernel of SUSE cloud images, and the role stops on them.

## Role variables

| Variable | Default | Description |
|---|---|---|
| `ktls_init_local_dir` | `{{ inventory_dir }}/ktls` | Control node directory for the generated CA and node certificates; holds the CA private key |
| `ktls_init_ca_cert` | `""` | Control node path of your own CA certificate |
| `ktls_init_cert` | `""` | Control node path of the node certificate, per host |
| `ktls_init_key` | `""` | Control node path of the node private key, per host |
| `ktls_init_peer_name` | `{{ inventory_hostname }}` | DNS name in the generated node certificate |
| `ktls_init_cert_ips` | `replication_ip`, else `ansible_host`, else `inventory_hostname` | IPv4 or IPv6 addresses in the generated node certificate |
| `ktls_init_debug` | `false` | Add `[debug]` with `loglevel=1` to the `tlshd` configuration, which logs successful handshakes |

### Certificates

By default the role creates a CA on the control node in `ktls_init_local_dir` and signs a certificate for each node there.
The CA key never leaves the control node.
Each node gets the CA certificate, its own certificate and its own key.
The role installs the key with mode `0600`.
The default directory sits next to the inventory file.
Clusters that share one inventory directory share the CA unless `ktls_init_local_dir` differs.

> [!IMPORTANT]
> `ktls_init_local_dir` holds the CA private key.
> Keep it out of version control, for example with a `.gitignore` entry.

Reruns reuse the CA.
The role signs a new certificate only for a node that has none, whose names changed, whose key is new, or whose certificate the current CA did not sign.

The CA and node certificates that the role creates are valid for 10 years (3650 days), and the role does not renew them.
To renew them, delete the files in `ktls_init_local_dir` and run the role again.
The role then creates a new CA and signs a new certificate for every node.

Each node certificate covers these names:

- `DNS:` with `ktls_init_peer_name`. DRBD sends the peer's node name as the TLS peer name, and `tlshd` checks it against the certificate. With LINSTOR, this is the LINSTOR node name, which defaults to the inventory host name.
- `IP:` with each address in `ktls_init_cert_ips`. An entry that is not an IP address goes in as a DNS name.

The certificates have the extended key usages `serverAuth` and `clientAuth`, because every node is both a TLS client and a TLS server.

To use certificates from your own CA, set `ktls_init_ca_cert`, `ktls_init_cert` and `ktls_init_key` together.
The role then copies them and generates nothing.
Set `ktls_init_cert` and `ktls_init_key` per host.

### Supported distributions

The role installs `ktls-utils` from the distribution's own repositories.
These versions completed DRBD TLS handshakes with each other in testing with DRBD 9.3.5:

| Distribution | `ktls-utils` | Configuration file the role writes | Notes |
|---|---|---|---|
| RHEL 9 | 0.11 | `/etc/tlshd.conf` | |
| RHEL 10 | 1.2.1 | `/etc/tlshd.conf` | |
| openSUSE Leap 16.0, SLES 16.0 | 0.10 | `/etc/tlshd.conf` | |
| Ubuntu 26.04 | 1.3.0 | `/etc/tlshd/config` | |
| Ubuntu 24.04 | 0.9 | `/etc/tlshd.conf` | The role also adds the CA to the system truststore |
| Debian 13, Proxmox VE 9 | 1.0.0 | `/etc/tlshd.conf` | Proxmox VE installs the Debian package |

The LINBIT `drbd-9` package repository contains newer `ktls-utils` builds for RHEL 9, Debian, Ubuntu, and SUSE than these distributions ship, which supersede the distribution's package when that repository is enabled.
The role reads the installed version on every run, so it writes the configuration file that version reads: `/etc/tlshd/config` for 1.3.0 and newer, `/etc/tlshd.conf` for older versions.
The role removes the file that the installed version does not read, because `/etc/tlshd.conf` wins when both files exist.
`tlshd` reads its configuration only at startup, so the role restarts it when the configuration or a certificate changes.

For `ktls-utils` older than 0.10 on the Debian OS family, the role adds the CA to `/usr/local/share/ca-certificates/` and runs `update-ca-certificates`.
On those nodes the CA becomes trusted system-wide, and the role removes it again once `ktls-utils` is 0.10 or newer.

## Turning TLS on

Run the role before you turn TLS on.
A failed TLS handshake leaves the DRBD connection `StandAlone` until you run `drbdadm adjust`.

In a DRBD resource file, set `tls yes` in the `net` section:

```text
resource r0 {
  net {
    tls yes;
  }
  ...
}
```

With LINSTOR, set the `DrbdOptions/Net/tls` property on a resource definition, a resource group or the controller:

```sh
linstor resource-definition set-property r0 DrbdOptions/Net/tls yes
```

## Dependencies

None.

## Example playbook

Prepare every node with a generated CA:

```yaml
- name: Prepare DRBD nodes for TLS
  hosts: all
  any_errors_fatal: true
  become: true
  tasks:
    - name: Set up DRBD kTLS
      ansible.builtin.import_role:
        name: linbit.drbd.ktls_init
```

Copy certificates from your own CA, one certificate and key per host:

```yaml
- name: Prepare DRBD nodes for TLS with your own CA
  hosts: all
  any_errors_fatal: true
  become: true
  tasks:
    - name: Set up DRBD kTLS
      ansible.builtin.import_role:
        name: linbit.drbd.ktls_init
      vars:
        ktls_init_ca_cert: "{{ playbook_dir }}/pki/ca.crt"
        ktls_init_cert: "{{ playbook_dir }}/pki/{{ inventory_hostname }}.crt"
        ktls_init_key: "{{ playbook_dir }}/pki/{{ inventory_hostname }}.key"
```

## License

MIT

## Author information

[LINBIT](https://linbit.com)
