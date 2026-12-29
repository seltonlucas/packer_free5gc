# packer_free5gc

Packer template for the Ubuntu 20.04 image with microk8s, the gtp5g kernel module and the settings free5gc needs, used by the on-demand pipeline as profile `prebuilt`.

## Build

Run both builds, in this order, in a container with `/dev/kvm`, Packer, QEMU (`kvm`), genisoimage and Ansible:

```sh
docker run --rm --device /dev/kvm -v "$PWD":/work -w /work <image-with-packer-qemu-ansible> \
  sh -c 'packer init . && packer build -only="file.*" . && packer build -only="qemu.ubuntu" .'
```

The first build writes the cloud-init ISO that the second attaches.

### Preload container images

To bake a core's container images into the image, add `-var preload_images_file=<file>` to the second build. The file holds one fully qualified reference per line, with a tag, a digest or both (`docker.io/library/mysql:9.0.1`, `docker.io/<org>/<image>@sha256:<digest>`); empty lines and lines starting with `#` are skipped. The build pulls each image for `linux/amd64` into containerd's `k8s.io` namespace, the one the kubelet reads, and writes `<reference> <digest>` per image to `/etc/odim/preloaded-images.txt` in the image and to `output-<vm_name>/preloaded-images.txt`.

A pod then starts without pulling when its `imagePullPolicy` is `IfNotPresent` and its image normalises to a listed reference (`busybox:1.29` is `docker.io/library/busybox:1.29`). Without a policy, Kubernetes uses `IfNotPresent` for a reference with a tag other than `latest` or with a digest alone, and `Always` for `latest`, which asks the registry at every start even when the image is preloaded. A floating tag such as `latest` runs the digest recorded at build time. The OAI core keeps its list in `oai/oai-5g-basic/images.txt` of `openairinterface-osm`.

## Output and publish

The build writes `output-ubuntu-20.04-x86_64/ubuntu-20.04-x86_64.qcow2`.

1. Move it to `<file>`, such as `odim-packer-focal-<tag>.qcow2`, or `odim-packer-focal-<core>-<tag>.qcow2` for a build with preloaded images. The pipeline accepts letters, digits, `.`, `_` and `-`, starting with a letter or digit.
2. In the directory of `<file>`, run `sha256sum <file> > <file>.sha256`.
3. Upload `<file>` to the pipeline's image bucket under that new name, never over an existing object, and add the line of `<file>.sha256` to the pipeline repository's `images.sha256`.

## Use from the on-demand pipeline

The profile `prebuilt` of the pipeline repository (`terraform-libvirt-selton-vim-on-demand`) boots the image file pinned in `scripts/odim_profiles.py`, without guest provisioning; a build with preloaded images gets a profile of its own there. Each run checks the download against the pipeline's `images.sha256`. To use a build, publish it and change the pinned name.

## Notes

- gtp5g is pinned to `v0.9.16`. The UPF image `v4.0.0` only loads with gtp5g `>=0.9.5` and `<0.10.0`.
- microk8s comes from snap channel `1.26`. Addons: storage, community, dns, multus, ingress. The `helm3` addon is not enabled.
- The build VM's hostname (`ubuntu-microk8s`), machine-id and SSH host keys stay in the image: the cleanup scripts of the template are commented out. MicroK8s registered its node under that hostname: on a VM whose cloud-init sets another hostname, pods are scheduled to `ubuntu-microk8s` and never start, so keep it.

## Security notes

The template sets a build password for `packer`, enables SSH password login and grants passwordless sudo. The image keeps all three, so use it in an isolated lab only. The build leaves the password in `boot-*/user-data`; do not commit that file.

## Versioning

Tag the commit that builds an image and put the tag in the file name. Record the commit and the sha256 with the results that use the image. Never move a published tag.
