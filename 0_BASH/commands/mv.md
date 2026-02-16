# mv

`mv` (move) is used to move files or directories, and to rename them.

## Usage

`mv` can be used to:

- Move a file or directory to another location
- Rename a file or directory

## Examples

- Move a file to another directory.

        mv file.txt /home/user/Documents/

- Rename a file.

        mv oldname.txt newname.txt

Behavior:

- If the target is a directory, the file is moved into that directory.
- If the target is a new name, the file is renamed.

## Notes

- `mv` does not create a copy; the original file is moved.
- When moving files across filesystems, `mv` performs a copy and then deletes the original.
- Existing files may be overwritten unless options are used.

## Learning

- man mv
