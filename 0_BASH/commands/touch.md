# touch

`touch` is used to create empty files or update file timestamps.

## Usage

`touch` can be used to:

- Create one or more empty files
- Update the access time and modification time of existing files

## Examples

    touch file.txt

    touch file1.txt file2.txt

Behavior:

- If the file does not exist, it will be created.
- If the file already exists, only its timestamps will be updated.

## Notes

- `touch` does not modify file contents.
- It is commonly used in scripting to ensure a file exists.
- Timestamps updated by default are access time and modification time.

## Learning

- man touch
