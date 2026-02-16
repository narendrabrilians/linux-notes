# Globbing

## Explanation

Globbing is the process where the shell expands patterns into matching filenames
before a command is executed.

This expansion is performed by Bash itself, not by the command.

Globbing is commonly used to operate on multiple files using wildcard patterns.

## Wildcards

### `*` (asterisk)

Matches zero or more characters.

Example:

        mv *.jpg images/

This moves all files ending with `.jpg` into the `images` directory.

### `?` (question mark)

Matches exactly one character.

Example:

        echo IMG?5555.*

Output:

        IMG_5555.MOV IMG-5555.SRT

In this case:

- `_` and `-` each match a single `?`
- `*` matches the remaining characters

### `[0-9]` (character class)

Matches exactly one character from the specified set.

Example:

        echo IMG_5[0-9][0-9][0-9].*

This matches filenames such as:

        IMG_5001.jpg
        IMG_5123.png

## Important Notes

- Globbing happens before the command runs.
- If no files match the pattern, Bash usually passes the pattern unchanged.
- Quoting prevents globbing.

Example:

        echo "*.jpg"

This prints `*.jpg` literally, without expansion.

## Learning

- man bash  
  See the section: Pathname Expansion
