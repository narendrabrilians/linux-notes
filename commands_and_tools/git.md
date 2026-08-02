# `git`

**Pengertian**

`git` adalah distributed version control system. Untuk admin Linux, Git berguna untuk versioning script, konfigurasi, dokumentasi, dan review perubahan operasional.

**Syntax**

```bash
git [COMMAND] [OPTIONS]
```

**Command umum**

```bash
git status
git diff
git add file
git commit -m "Update config"
git log --oneline
git switch -c change-name
git pull
git push
```

**Catatan sysadmin/security**

Jangan commit secret seperti password, token, private key, certificate private material, atau file environment sensitif. Gunakan `.gitignore` dan secret scanning bila tersedia.

