# Multiple Commands

## Explanation

`command1; command2;` is used to execute multiple commands sequentially on a single line.

Each command is executed **regardless of whether the previous command succeeds or fails**.

The semicolon (`;`) acts only as a command separator.

## Example

    echo "Hello"; pwd; ls

Output:

    Hello
    /home/user
    file1  file2  folder1

This means:

1. Print the text "Hello"
2. Display the current working directory
3. List the contents of that directory

## Notes

- The `;` separator does not check the exit status of the previous command.
- All commands separated by `;` will always be executed in order.

- To execute the next command **only if the previous command succeeds**, use `&&`.

- To execute the next command **only if the previous command fails**, use `||`.

## Variations

    mkdir test; cd test; touch file1

This will:

1. Create a directory named `test`
2. Change into the `test` directory
3. Create a file named `file1`

Even if one command fails, the following commands will still run.

## Learning

- `man bash`  
  See the section: _Lists_ → _List Terminators_

- `help`
