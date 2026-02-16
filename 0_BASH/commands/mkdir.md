# mkdir

`mkdir` (make directory) is used to create new directories.

## Example

    mkdir folder

This creates a directory named `folder` in the current working directory.

## Notes

- `mkdir` fails if the directory already exists, unless additional options are used.
- Parent directories must exist unless the `-p` option is specified.

Example with parent directories:

    mkdir -p parent/child

## Learning

- man mkdir
