# Environment Variables

Environment Variables digunakan untuk menyimpan **informasi konfigurasi dan settings** yang memengaruhi perilaku shell.

- **By convention:** ditulis dengan **UPPERCASE**.  

## List Environment Variables

```bash
env
```

## Akses Environment Variables

```bash
echo "${PWD}"
echo "${USER}"
echo "${PATH}"
echo "${PATH}/something"

echo "$PATH"
echo $PATH
```

## Contoh Environment Variables
- `HOME`: current user's home directory  
- `PWD`: current directory path  
- `USER`: current user's username  

## Set & Unset Environment Variables

### Set

```bash
export VAR=value
export COUNTRY='Indonesia'
```

### Overwrite

```bash
VAR=new-value
```

### Unset

```bash
unset VAR
```
