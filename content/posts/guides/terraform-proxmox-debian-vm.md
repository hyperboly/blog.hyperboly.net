---

title: "Terraform Create a Proxmox Debian VM"
date: 2026-04-20T11:17:20+08:00
author: John Wu
description:
tags: ['tech', 'guides']
toc: true
draft: true

---

# Goals

The goals of this guide is to:

1. Set up a user that terraform can use to access and modify proxmox
2. Set up terraform so that it can use the Proxmox user
3. Create a Debian VM using terraform

For the Debian VM, I will take the approach of using a Debian 13 (Trixie) generic cloud image and use Cloud Init to configure it.
Later on I will write an article of how I used the Debian netinst image to create a "golden image," but I've found the effort for that is not worth it compared to using the Debian cloud image.

# User Setup

You'll need to create a new user with a new token:

```sh
pveum user add terraform@pve
pveum role add Terraform -privs "Realm.AllocateUser, VM.PowerMgmt, VM.GuestAgent.Unrestricted, Sys.Console, Sys.Audit, Sys.AccessNetwork, VM.Config.Cloudinit, VM.Replicate, Pool.Allocate, SDN.Audit, Realm.Allocate, SDN.Use, Mapping.Modify, VM.Config.Memory, VM.GuestAgent.FileSystemMgmt, VM.Allocate, SDN.Allocate, VM.Console, VM.Clone, VM.Backup, Datastore.AllocateTemplate, VM.Snapshot, VM.Config.Network, Sys.Incoming, Sys.Modify, VM.Snapshot.Rollback, VM.Config.Disk, Datastore.Allocate, VM.Config.CPU, VM.Config.CDROM, Group.Allocate, Datastore.Audit, VM.Migrate, VM.GuestAgent.FileWrite, Mapping.Use, Datastore.AllocateSpace, Sys.Syslog, VM.Config.Options, Pool.Audit, User.Modify, VM.Config.HWType, VM.Audit, Sys.PowerMgmt, VM.GuestAgent.Audit, Mapping.Audit, VM.GuestAgent.FileRead, Permissions.Modify"
pveum aclmod / -user terraform@pve -role Terraform
pveum user token add terraform@pve provider --privsep=0
```

Make sure you copy the token value, as it will not be displayed again.

## SSH Setup

If you would like to:

1. Upload snippets
2. Import disks via source_file.path (local file transfer to node)
3. Configure idmap entries for LXCs

Then you'll want to set up ssh.

```sh
useradd -m terraform
visudo -f /etc/sudoers.d/terraform
```

In `visudo`, add

```txt
terraform ALL=(root) NOPASSWD: /usr/sbin/pvesm
terraform ALL=(root) NOPASSWD: /usr/sbin/qm
terraform ALL=(root) NOPASSWD: /usr/bin/tee /var/lib/vz/snippets/[a-zA-Z0-9_][a-zA-Z0-9_.-]*
terraform ALL=(root) NOPASSWD: /usr/bin/sed -i * /etc/pve/lxc/*.conf
terraform ALL=(root) NOPASSWD: /usr/bin/tee -a /etc/pve/lxc/*.conf
```

If you're not using the default `local` datastore for snippetes, change:

```diff
--terraform ALL=(root) NOPASSWD: /usr/bin/tee /var/lib/vz/snippets/[a-zA-Z0-9_][a-zA-Z0-9_.-]*
++terraform ALL=(root) NOPASSWD: /usr/bin/tee /mnt/pve/cephfs/snippets/[a-zA-Z0-9_][a-zA-Z0-9_.-]*
```

Make sure to change the path after `/usr/bin/tee`.

Finally you'll need to copy your public key to the user under `~/.ssh/authorized_keys` like normal.

# Terraform Setup

## Provider Section

```tf
terraform {
  required_version = ">=1.5.0"
  required_providers {
    proxmox = {
      source  = "bpg/proxmox"
      version = ">=0.99.0"
    }
  }
}

provider "proxmox" {
  endpoint  = "https://127.0.0.1:8006"
  api_token = "aaaa-bbbb-cccc-dddd"
  insecure  = true
  ssh {
    agent = true
    username = "terraform"  # required when using api_token
    private_key = file("~/.ssh/terraform")
    node {
      name = "pve"
      address = "127.0.0.1"
      port = 2200
    }
  }
}
```

## 

# VM Creation and Cloud Init Setup
