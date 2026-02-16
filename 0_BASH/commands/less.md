# less

`less` is used to read large files interactively.

It allows scrolling, searching, and navigation without loading the entire file into memory.

## Example

        less data.txt

## Navigation

- `f`  
  Move forward one page

- `b`  
  Move backward one page

- `50p`  
  Jump to 50% of the file

- `=`  
  Show the current position in the file

- `-N`  
  Toggle line numbers

## Searching

- `/word`  
  Search forward for a word

- `?word`  
  Search backward for a word

## Exit

- `q`

## Notes

- `less` does not modify files.
- It is commonly used to inspect logs and large text files.
- Many commands are similar to `vi` navigation.

## Learning

- man less
