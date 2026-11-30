# packer_free5gc

Builds an Ubuntu 20.04 image with microk8s 1.26 (storage, community, dns, multus, ingress), the gtp5g kernel module and the sysctl, CNI and kubelet settings that free5gc needs.

## Build

The qemu builder needs KVM. In a container (needs `/dev/kvm`; Packer, QEMU, genisoimage and Ansible installed):

```
docker run --rm --device /dev/kvm -v "$PWD":/work -w /work <image-with-packer-qemu-ansible> \
  sh -c 'packer init . && packer build -only="file.*" . && packer build -only="qemu.ubuntu" .'
```

The first build writes the cloud-init ISO that the second one attaches, so they must run in this order. The result is `output-ubuntu-20.04-x86_64/ubuntu-20.04-x86_64.qcow2` (about 3 GB, about 13 minutes with KVM).

## Notes

- gtp5g is pinned to `v0.9.16`: the free5gc UPF `v4.0.0` only loads with gtp5g `>=0.9.5` and `<0.10.0`.
- The image keeps the build VM's hostname, machine-id and SSH host keys, because the cleanup scripts under `scripts/` are not enabled in the template.
- The `helm3` addon is not enabled; enable it before installing charts with `microk8s helm3`.
- The login user is `packer` (see `qemu-ubuntu.pkr.hcl`).
