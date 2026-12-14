# proxmox-cloudinit-template

Build a versioned Ubuntu cloud-init template on Proxmox, end to end:
download the official cloud image, customize it offline with
`virt-customize`, create the VM, import the disk, wire up cloud-init, and
convert to a template.

## Requirements

- Run **on the Proxmox host** as root (`qm` must be on PATH)
- `apt install libguestfs-tools` (provides `virt-customize`)
- Outbound HTTPS (Ubuntu cloud-images + `github.com/<user>.keys`)

## Usage

    ./make-template.sh

That's it — sensible defaults are set in the config block at the top of the
script. Override any knob per run via the environment:

    VMID=1001 TEMPLATE_NAME=ubuntu-resolute-20261214-beta ./make-template.sh

## Config knobs

| Var | Default | Meaning |
| --- | --- | --- |
| `VMID` | `1000` | VMID to build as — the standing template slot; the guard aborts up front if it's occupied anywhere in the cluster, prompting you to destroy the old template first |
| `TEMPLATE_NAME` | `ubuntu-resolute-<yyyymmdd>` | Template name; date slug auto-added |
| `STORAGE` | `local-zfs` | Storage for the imported disk, EFI disk, and cloud-init drive |
| `DISK_GB` | `32` | Root fs is grown to this **before** customizing (stock image is ~2.3 GB — too small for docker + upgrades). No qcow2 reconversion needed: the raw file is sparse and `qm importdisk` lands it on ZFS, which is COW/sparse anyway |
| `TIMEZONE` | `America/Chicago` | Baked into the image (clones need no cloud-init tz) |
| `IMAGE` / `IMAGE_URL` | resolute amd64v3 current | Cloud image to build from |
| `GITHUB_USER` | `lostapathy` | SSH keys pulled from `https://github.com/<user>.keys` |
| `CIUSER` | `joe` | cloud-init user — created in the image at build time (password-locked, `docker` group), gets sudo + SSH keys via cloud-init |
| `BRIDGE` | `vmbr0` | bridge for `net0` |
| `TAGS` | `noalerts,nobackup` | Proxmox tags applied to the template (clones inherit them) |
| `EXTRA_PKGS` | qemu-guest-agent, docker.io, docker-compose-v2, docker-buildx | Packages installed into the image |
| `MIN_FREE_GB` | `8` | Free space required where `WORKDIR` lives (the build writes several GB of real data there — usually the host root FS) |

## What the script does

1. Preflight: `qm`/`virt-customize` present, VMID free cluster-wide (`pvesh get /cluster/resources`), enough free space where `WORKDIR` lives
2. Fetches SSH keys from the GitHub profile (snapshot at build time)
3. Downloads the qcow2 cloud image, verifies it against the published
   `SHA256SUMS`, converts to raw, then grows disk + root
   partition + filesystem to `DISK_GB` (qemu-img resize + parted resizepart +
   resize2fs — virt-resize is unsafe on Ubuntu cloud images, it renumbers
   partitions and breaks boot)
4. `virt-customize`: installs packages, creates `$CIUSER` (password-locked,
   in the `docker` group), drops snapd/open-vm-tools, sets the timezone,
   dist-upgrades, cleans up, truncates `/etc/machine-id`
5. `qm create` (q35 + OVMF, x86-64-v4, `--tags`, net on `$BRIDGE`) →
   `qm importdisk` (volume name captured from its output, not hardcoded) →
   attach with SSD/discard → cloud-init drive (user `$CIUSER`, DHCP, SSH keys,
   no password)
6. `qm template` — done; clone new VMs from it

## Updating templates

Templates are immutable. To update, run the script again with a fresh `VMID`
— the date slug gives you a new versioned template — then delete the old one
once its linked clones are gone. Full clones of the old template are
unaffected; they self-patch via `unattended-upgrades`
