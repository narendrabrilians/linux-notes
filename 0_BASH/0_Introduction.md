# Bash Introduction

## What is Bash?

**Bash (Bourne Again Shell)** is a Unix/Linux shell used to execute commands and scripts.  
It acts as an interface between the user and the operating system, allowing users to interact with the system through text-based commands.

Bash is:

- A command-line interpreter
- A scripting language
- The default shell on many Linux distributions

## Example Command: `echo -n 'Message'`

### Command Breakdown

- **`echo`**  
  A Bash builtin command used to print text to standard output (stdout).

- **`-n`**  
  An option that prevents a trailing newline from being printed after the output.

- **`'Message'`**  
  An argument (a string literal) that will be displayed.

### Explanation

    echo -n 'Message'

This is a single Bash command line composed of:

- a command (`echo`)
- an option (`-n`)
- an argument (`'Message'`)

The output will be printed without moving to a new line.

## Key Takeaways

- Bash executes commands such as:
  - `echo`
  - `ls`
  - `cd`
  - and many others

- A Bash command generally consists of:
  - Command
  - Option(s) (optional)
  - Argument(s) (optional)

## Learning Resources

- GNU Bash Manual  
  https://www.gnu.org/software/bash/manual/bash.html

- Local documentation:

        man bash
        man echo

## Important Notes

- `echo` is a Bash builtin, but some systems also provide `/bin/echo`.
- The behavior of `echo` (especially `-n`) may vary across shells.
- For portable shell scripts, `printf` is often preferred over `echo`.
