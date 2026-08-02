# `docker`

**Pengertian**

`docker` mengelola container, image, network, volume, dan Docker Engine object lain. Container berbagi kernel host dan memakai primitives seperti namespaces dan cgroups.

**Syntax**

```bash
docker [COMMAND] [OPTIONS]
```

**Command umum**

```bash
docker ps
docker images
docker run --rm nginx
docker logs <container>
docker inspect <container>
docker exec -it <container> sh
docker volume ls
docker network ls
```

**Catatan sysadmin/security**

Akses ke Docker daemon socket sangat sensitif. Jangan expose `/var/run/docker.sock` ke container sembarangan. Batasi privilege, capability, mount, dan user runtime.

