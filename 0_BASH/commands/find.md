# find

`find` is used to search for files and directories based on specified criteria.

It recursively searches from a given starting path.

## Basic Usage

Search all files and directories in the current directory:

        find .

## Filtering by Type

- Find files only:

        find . -type f

- Find directories only:

        find . -type d

## Filtering by Time

- Find files modified less than 7 days ago:

        find . -type f -mtime -7

Notes:

- `-mtime` refers to modification time, measured in days.
- `-7` means less than 7 days ago.

## Filtering by Size

- Find files larger than 10 MB:

        find . -type f -size +10M

Notes:

- `+` means greater than the specified size.
- Common size suffixes include:
  - `k` (kilobytes)
  - `M` (megabytes)
  - `G` (gigabytes)

## Important Notes

- `find` evaluates conditions from left to right.
- It is extremely powerful and commonly used in scripting and security analysis.
- Care should be taken when combining `find` with commands that modify or delete files.

## Learning

- man find
