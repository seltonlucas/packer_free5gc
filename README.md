# packer_free5gc

Packer template for the Ubuntu 20.04 image with microk8s, the gtp5g kernel module and the settings free5gc needs, used by the on-demand pipeline as profile `prebuilt`.

## Build

Run both builds, in this order, in a container with `/dev/kvm`, Packer, QEMU (`kvm`), genisoimage and Ansible:

```sh
docker run --rm --device /dev/kvm -v "$PWD":/work -w /work <image-with-packer-qemu-ansible> \
  sh -c 'packer init . && packer build -only="file.*" . && packer build -only="qemu.ubuntu" .'
```

The first build writes the cloud-init ISO that the second attaches.

## Output and publish

The build writes `output-ubuntu-20.04-x86_64/ubuntu-20.04-x86_64.qcow2`.

1. Move it to `<file>`, such as `odim-packer-focal-<tag>.qcow2`. The pipeline accepts letters, digits, `.`, `_` and `-`, starting with a letter or digit.
2. In the directory of `<file>`, run `sha256sum <file> > <file>.sha256`.
3. Copy both files to `<image-dir>`, the image server directory on the libvirt host.

## Use from the on-demand pipeline

The profile `prebuilt` of the pipeline repository (`terraform-libvirt-selton-vim-on-demand`) boots the image file pinned in `scripts/odim_profiles.py`, without guest provisioning. Each run checks the download against the `.sha256` file. To use a build, publish it and change the pinned name.

## Notes

- gtp5g is pinned to `v0.9.16`. The UPF image `v4.0.0` only loads with gtp5g `>=0.9.5` and `<0.10.0`.
- microk8s comes from snap channel `1.26`. Addons: storage, community, dns, multus, ingress. The `helm3` addon is not enabled.
- The build VM's hostname (`ubuntu-microk8s`), machine-id and SSH host keys stay in the image: the cleanup scripts of the template are commented out.

## Security notes

The template sets a build password for `packer`, enables SSH password login and grants passwordless sudo. The image keeps all three, so use it in an isolated lab only. The build leaves the password in `boot-*/user-data`; do not commit that file.

## Versioning

Tag the commit that builds an image and put the tag in the file name. Record the commit and the sha256 with the results that use the image. Never move a published tag.
