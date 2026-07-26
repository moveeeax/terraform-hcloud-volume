# terraform-hcloud-volume

> Block storage that tells you its device path and argues before it disappears.

**Status:** 🚧 In development

## Overview

Terraform module that manages a Hetzner Cloud block storage volume and its attachment. Exposes the device path and guards against a destroy that would take the only copy of the data with it.

## Features

- Creates an `hcloud_volume` with an explicit size, location or server-derived placement, and format
- Optional `hcloud_volume_attachment` to a server, with `automount` left off by default so the mount is yours to declare
- `prevent_destroy` lifecycle guard plus a `deletion_protection` input, so an unplanned destroy stops at plan time
- Outputs the stable `/dev/disk/by-id/...` device path for fstab and cloud-init templates
- Size-shrink precondition, because Hetzner volumes only grow and a smaller value would silently fail mid-apply
- Labels passed through for backup tooling and inventory selectors

## Stack

Terraform + the hetznercloud/hcloud provider.

## Usage

```hcl
module "data_volume" {
  source = "github.com/moveeeax/terraform-hcloud-volume"

  name      = "pg-data"
  size      = 100
  format    = "ext4"
  server_id = module.db_server.id

  deletion_protection = true

  labels = {
    role = "database"
  }
}
```

## License

MIT
