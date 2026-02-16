# ls

`ls` is used to list files and directories in the current directory.

## Basic Examples

- List directory contents.

        ls

- Show detailed information (permissions, size, owner, modification time).

        ls -l

- Show all files, including hidden files (starting with `.`), in detailed format.

        ls -al

## Common Options

- `-a`  
  Show all files, including hidden files.

- `-r`  
  Reverse the sorting order.

- `-t`  
  Sort by modification time (newest first).

## Option Combination Example

    ls -lrt

Explanation:

- `-l` enables detailed format
- `-r` reverses the order
- `-t` sorts by modification time

This displays files from the oldest to the newest with detailed information.

## Learning

- `man ls`
