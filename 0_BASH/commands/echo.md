# echo

`echo` is used to display text to standard output (stdout).

## Examples

    echo "Kebaikan"

    echo -n "No newline"

- `-n`  
  Prevents a trailing newline (`\n`) from being added at the end of the output.

Notes:

- `echo` is a Bash builtin command.
- Option behavior may vary between different shells.
- For portable shell scripts, `printf` is often preferred over `echo`.

## Learning

- `man echo`
