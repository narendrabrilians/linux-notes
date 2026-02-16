# rmdir

`rmdir` (remove directory) is used to delete empty directories only.

## Example

        rmdir empty-folder

This command will fail if the directory is not empty.

## Notes

- `rmdir` cannot remove directories that contain files or subdirectories.
- It is mainly used for safely removing empty directories.
- For non-empty directories, use `rm -r`.

## Learning

- man rmdir
