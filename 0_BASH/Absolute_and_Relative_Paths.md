# Absolute and Relative Paths

## Absolute Paths

An absolute path is a complete path that starts from the root directory (`/`).  
It specifies the full location of a file or directory within the filesystem.

### Characteristics

- Always starts with `/`
- Does not depend on the current working directory
- Always resolves to the same location regardless of where you are

Note:

- The tilde (`~`) is not part of the filesystem itself.
- `~` is expanded by the shell to the current user's home directory.

### Examples

- Full path to the `user` directory inside `/home`.

        /home/user

- Path to the `Desktop` directory inside the current user's home directory.  
  The `~` symbol represents `/home/username`.

        ~/Desktop

## Relative Paths

A relative path is a path defined relative to the current working directory.

### Characteristics

- Does not start with `/`
- Depends on the current working directory
- Shorter and commonly used for local navigation

### Examples

- Access the `Desktop` directory from the current directory.  
  The dot (`.`) represents the current directory.

        ./Desktop

- Equivalent to `./Desktop` when referring to a directory in the current location.

        Desktop

- Access the `Desktop` directory from the parent directory.  
  The double dot (`..`) represents one level up.

        ../Desktop

## Key Notes

- Absolute paths are predictable and unambiguous.
- Relative paths are context-dependent but more concise.
- Understanding both is essential for directory navigation, scripting, and security work.
