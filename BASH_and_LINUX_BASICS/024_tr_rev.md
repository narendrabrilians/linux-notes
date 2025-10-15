# tr (translate)

`tr` digunakan untuk menerjemahkan, mengganti, atau menghapus karakter.

## Ganti karakter tunggal

```bash
echo 'bash' | tr 'b' 'd'
# output: dash
```

## Ganti beberapa karakter

```bash
echo 'bash' | tr 'ba' 'db'
# output: dbsh
```

## Ganti rentang karakter

```bash
echo 'bash' | tr 'a-z' '.'
# output: ....
```

## Uppercase dan lowercase

```bash
echo 'bash' | tr 'a-z' 'A-Z'
# output: BASH
```

## Hapus karakter tertentu

```bash
echo 'Test Bash' | tr -d ' '
# output: TestBash
```

# rev (reverse)

`rev` digunakan untuk membalik urutan karakter.

```bash
echo 'Ayam Bakar' | rev
# output: rakaB mayA
```
