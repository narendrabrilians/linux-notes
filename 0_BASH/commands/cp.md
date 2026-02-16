# cp

`cp` (copy) is used to copy files or directories.

## Examples

- Copy a file to a new file.

        cp file.txt backup.txt

- Copy a file to another directory.

        cp file.txt /home/user/Documents/

## Copying Directories

To copy a directory and all of its contents recursively:

        cp -R folder/ folder-copy/

- The `-R` (or `--recursive`) option copies directories and their contents recursively.

## Notes

- By default, `cp` copies only files, not directories.
- Existing files may be overwritten unless options are used.
- File permissions and ownership may vary depending on options and user privileges.

## Learning

- man cp
