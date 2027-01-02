# sa-gluster-fs

[![CI](https://github.com/softasap/sa-gluster-fs/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/softasap/sa-gluster-fs/actions/workflows/ci.yml)

Installs basic gluster fs server package.

GlusterFS is a scalable network filesystem. Using common off-the-shelf hardware, you can create large, distributed storage solutions for media streaming, data analysis, and other data- and bandwidth-intensive tasks. GlusterFS is free and open source software.

Since the 2026-12 boilerplate upgrade the role can also FORM a gluster
cluster for you: peer-probe a set of nodes, create brick directories,
create + start replica volumes and wire fuse mounts into fstab. The
install-only legacy behavior stays the default (cluster lists empty).

## Supported platforms

| Platform | Source | Observed version (2026-12-30) |
|---|---|---|
| Ubuntu 24.04 (noble) | universe archive | 11.1-4ubuntu0.1 |
| Ubuntu 26.04 (resolute) | universe archive | 11.2-2 |
| Debian 13 (trixie) | main archive | 11.1-6 |
| EL9 (Rocky 9 / CentOS Stream 9) | CentOS Storage SIG `gluster-11` repo (wired by the role) | 11.2-1.el9 |

Dropped: **Alpine** - the alpine 3.19 package index carries no glusterfs
package at all (checked live on pkgs.alpinelinux.org), so there is nothing
to install there.

Gluster is distro/SIG-tracked by policy (the role installs whatever the
platform's archive/SIG carries - there is no version pin).

Example of usage (all parameters are optional)

Simple

  roles:
    - {
        role: "sa-gluster-fs"
      }


Advanced (legacy interface - pin the release line used for the EL SIG repo
and, when opted in, the ubuntu PPA suffix):

  roles:
    - {
        role: "sa-gluster-fs",
        glusterfs_release: "11"
      }

Note: the legacy variable `glusterfs_version` (which selected the 2018-era
ppa:gluster/glusterfs-3.7) was renamed to `glusterfs_release` and its
meaning widened: it now selects the EL Storage SIG repo line
(`gluster-<release>`) and the optional PPA suffix. The PPA is OFF by
default - distro archives carry newer gluster versions than the old PPA.
Set `glusterfs_apt_ppa: true` to restore the legacy PPA path.

## Role variables

| Variable | Default | Meaning |
|---|---|---|
| `glusterfs_release` | `"11"` | release line: EL Storage SIG repo + optional PPA suffix |
| `glusterfs_apt_ppa` | `false` | opt-in: add `ppa:gluster/glusterfs-<release>` on ubuntu before install |
| `glusterfs_service_state` / `glusterfs_service_enabled` | `started` / `true` | glusterd service management |
| `glusterfs_cluster_nodes` | `[]` | addresses of EVERY cluster member incl. this node; empty = legacy install-only |
| `glusterfs_node_address` | sorted-first IPv4 | this node's cluster address (deterministic on dual-homed boxes) |
| `glusterfs_brick_root` | `/srv/gluster/bricks` | brick dir root (one dir per volume per node) |
| `glusterfs_volumes` | `[]` | volumes to create+start: `{name: gv0, replica: 2}` - one brick per node per volume |
| `glusterfs_mounts` | `[]` | fuse mounts: `{path: /mnt/gv0, volume: gv0, opts, server}` - server defaults to the first peer |
| `glusterfs_probe_retries` / `glusterfs_probe_delay` | `12` / `10` | peer probe / connect settle wait |
| `glusterfs_mount_async_timeout` / `glusterfs_mount_async_poll` | `180` / `15` | first-mount hang bound (async/poll) |

Cluster formation notes:

- single-node deployments pass exactly one entry (their own address) and
  get a single-brick volume through the same task flow - a cluster of one.
- bricks on the root filesystem need `force` on volume create; the role
  applies it automatically. Put bricks on dedicated disks by overriding
  brick paths if you have them.
- mounts go through the first OTHER cluster node (clients do not mount via
  localhost on a cluster); single nodes mount via loopback.
- under the `docker_test` convention (molecule docker scenario) the role
  skips fuse mounts: glusterd, peer probing and volume create/start work at
  CLI level in containers, fuse mounts need a kernel fuse device.

## Cluster example

Two nodes (gl1, gl2) with a replica-2 volume mounted on both:

  - hosts: gl1
    roles:
      - role: "sa-gluster-fs"
        vars:
          glusterfs_cluster_nodes: ["10.0.0.11", "10.0.0.12"]
          glusterfs_node_address: "10.0.0.11"
          glusterfs_volumes:
            - { name: gv0, replica: 2 }
          glusterfs_mounts:
            - { path: /mnt/gv0, volume: gv0 }

  - hosts: gl2
    roles:
      - role: "sa-gluster-fs"
        vars:
          glusterfs_cluster_nodes: ["10.0.0.11", "10.0.0.12"]
          glusterfs_node_address: "10.0.0.12"
          glusterfs_volumes:
            - { name: gv0, replica: 2 }
          glusterfs_mounts:
            - { path: /mnt/gv0, volume: gv0 }

## Testing

Molecule scenarios (Poetry env, `make init` first):

- `make molecule-libvirt` - 4 VMs: a real 2-node replica-2 gluster cluster
  on ubuntu2404 (cross-node mount read/write + glusterd-restart survival
  proof) and single-node volume+mount round-trips on debian13 / rocky9.
  Bound with `systemd-run RuntimeMaxSec=5400s`.
- `make molecule-docker` - ubuntu2404 2-container CLI-level cluster +
  ubuntu2604 single node (install, glusterd, peers, volume create/start;
  no fuse mounts in containers by design).

Legacy test entry point: `tests/test.yml`
(`ansible-playbook -e role_under_test=sa-gluster-fs tests/test.yml`).

## Molecule installation guide

See molecule/default/INSTALL.rst (libvirt + vagrant-libvirt).
