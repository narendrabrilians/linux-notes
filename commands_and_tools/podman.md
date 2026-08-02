# `podman`

**Pengertian**

`podman` mengelola containers, pods, images, networks, dan volumes. Podman sering dipakai dengan model daemonless dan mendukung rootless containers.

**Syntax**

```bash
podman [COMMAND] [OPTIONS]
```

**Command umum**

```bash
podman ps
podman images
podman run --rm nginx
podman logs <container>
podman inspect <container>
podman exec -it <container> sh
podman pod ps
```

**Catatan sysadmin/security**

Rootless container mengurangi kebutuhan privilege root, tetapi tetap perlu memahami volume permission, user namespace, networking, dan SELinux/AppArmor policy.

