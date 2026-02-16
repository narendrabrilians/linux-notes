# rm

`rm` (remove) is used to delete files and directories.

## Removing Files

- Remove a single file.

        rm file.txt

- Remove multiple files.

        rm file1.txt file2.txt

## Removing Directories

To remove a directory and all of its contents recursively:

        rm -r folder/

- The `-r` (recursive) option removes directories and everything inside them.

## Notes

- Deleted files cannot be easily recovered.
- Use `rm` with caution, especially with recursive options.
- To get confirmation before deletion, the `-i` option can be used.

Example:

        rm -ri folder/

## Learning

- man rm
