The Tools & Commands Compendium page

# Template:
## Command
short explanation of the command
- flag 1
- flag 2

# Compendium





## ssh
lets you securely log into a remote machine and execute commands over an encrypted network connection. Example `ssh -N -L 14173:127.0.0.1:14173 -l <username> 130.208.246.187`
- -N "Do not execute a remote command" Useful for forwarding ports.
- -L Specifies connection to the given TCP Port or Unix socket on the locacl (client) host. (?? Improve text later) 


Forward routing tunnel.
Forwards TCP packets bound for `127.0.0.1:<LOCAL_PORT>` to `<SERVER_PORT>` on the server.
The packet is sent through SSH and encrypted and then sent locally to the server.
This means the port does not need to be open to the internet on the server.
    `ssh -L <LOCAL_PORT>:<SERVER_IP>:<SERVER_PORT> <USERNAME>@<SERVER_IP>` 




## Nmap
Scan most common TCP ports on the server target server (TCP). (use -sU for UDP requires root)
    `nmap <SERVER_IP>`

Scan ports from `<START_PORT> - <END_PORT>` on the server.
    `nmap -p <START_PORT>-<END_PORT> <SERVER_IP>`

Scan all ports on the server.
    `nmap -p- <SERVER_IP>`

Scan for active hosts on a subnet
    `nmap -sn <SUBNET_IP>/<MASK>` 


# Uncategorized tools from Lecture 3: CLI

## Bash

Bourne Again Shell (Bash) is a Unix shell used to execute commands, manipulate files and automate tasks through shell scripting. It is the default shell on many Linux distributions.

Example: bash some_script.sh

- -c - Executes a supplied command string.
- -i - Starts an interactive shell.
- -n - Checks a script for syntax errors without executing it.
- --version - Displays the installed Bash version.

## Zsh

Z shell (or Zsh) is similar to bash. It is a Unix shell that comes with additional customization. It is the default shell that comes wiht nodern macOS systems.

Example: zsh some_script.sh

- -c - Executes a supplied command string.
- -i - Starts an interactive shell.
- -n - Checks script syntax without executing it.
- --version - Displays the installed Zsh version.

## Powershell

A command-line shell and scripting language developed by Microsoft, primarily used for system administration and automation. Unlike Bash, PowerShell passes structured .NET objects through its pipelines rather than plain text.

Example: Get-ChildItem | Select-Object Name

- Get-Help - Displays documentation for a command.
- Get-Command - Lists or searches for available commands.
- Command - Executes a supplied PowerShell command.
- File - Executes a PowerShell script file.

## CMD

Command Prompt (CMD) is the legacy Windows command-line shell used to execute Windows commands and batch scripts (.bat and .cmd files).

Example: cmd /c dir

- /c - Executes a command and terminates CMD.
- /k - Executes a command and keeps CMD open.
- /? - Displays help information.

## WSL

Windows Subsystem for Linux (WSL) allows users to run a Linux environment, including Linux commands and shells, directly on Windows.

Example: wsl -d Ubuntu

- --install - Installs WSL and a Linux distribution.
- --list or -l - Lists installed Linux distributions.
- --verbose or -v - Displays additional information when listing distributions.

## pwd

Print Working Directory. Displays the absolute path of the directory the user is currently located in.

Example: pwd

- -L - Displays the logical path, preserving symbolic links.
- -P - Displays the physical path, resolving symbolic links.

## ls

Lists files and directories within a specified directory. Can also display ownership, permissions, file sizes and modification dates.

Example: ls -lah

- -l - Displays detailed information, including permissions and ownership.
- -a - Includes hidden files.
- -t - Sorts by modification time.

## cd

Change Directory. Changes the current working directory of the shell.

Example: cd /home/user/Documents

- cd .. - Moves to the parent directory.
- cd ~ - Moves to the user's home directory.
- cd / - Moves to the root directory.

## touch

Creates an empty file if the specified file does not exist. If the file already exists, it updates its timestamps by default.

Example: touch notes.txt

- -a - Changes only the access timestamp.
- -m - Changes only the modification timestamp.
- -c - Does not create a new file if it does not exist.
- -t - Sets a specific timestamp.

## cp

Copies files or directories from one location to another while leaving the original in place.

Example: cp notes.txt backup.txt

- -r or -R - Recursively copies directories and their contents.
- -i - Requests confirmation before overwriting a file.
- -v - Displays information about copied files.

## mv

Moves files or directories to another location or renames them.

Example: mv old.txt new.txt

- -i - Requests confirmation before overwriting a file.
- -n - Prevents overwriting existing files.
- -v - Displays information about moved files.

## rm

Removes files and directories from the filesystem. Files removed using rm are normally not moved to the recycle bin.

Example: rm old.txt

- -r or -R - Recursively removes directories and their contents.
- -f - Forces removal without confirmation and ignores nonexistent files.
- -i - Requests confirmation before removing each file.

## find

Searches through a directory tree for files and directories matching specified conditions, such as their name, type, size or permissions.

Example: find . -name '*.txt' -type f

- -name - Searches for a matching filename pattern.
- -iname - Performs a case-insensitive filename search.
- -type f - Searches for regular files.
- -type d - Searches for directories.
- -maxdepth N - Limits how deeply the directory tree is searched.

## man

Displays the manual page for a command, including its purpose, syntax, available options and usage information.

Example: man grep

- -k – Searches manual page names and descriptions for a keyword.
- -f – Displays a short description of a command.
- /pattern – Searches within an open manual page.

## history

Displays previously executed commands from the shell's command history.

Example: history 20

- history N - Displays the last N history entries.
- -c - Clears the current Bash history list.
- -a - Appends new history entries to the history file.

## cat

Concatenate. Reads files and writes their contents to standard output. Can also combine multiple files into a single output stream.

Example: cat file1.txt file2.txt

- -n - Displays line numbers.
- -b - Numbers non-empty lines only.
- -s - Collapses consecutive empty lines.

## less

Displays text files one screen at a time, allowing the user to navigate through large files without printing everything to the terminal.

Example: less application.log

- -n - Displays line numbers.
- -s - Prevents long lines from wrapping.
- /pattern - Searches forward for a pattern.

## head

Displays the beginning of a file or input stream. By default, it displays the first 10 lines.

Example: head -n 5 file.txt

- -n N - Displays the first N lines.
- -c N - Displays the first N bytes.

## tail

Displays the end of a file or input stream. By default, it displays the last 10 lines. Frequently used to monitor log files.

Example: tail -f application.log

- -n N - Displays the last N lines.
- -c N - Displays the last N bytes.
- -f - Continuously displays new data appended to a file.

## grep

Global Regular Expression Print. Searches text or files for lines matching a specified pattern. Commonly used to identify errors, filter logs and extract relevant information.

Example: grep -in "error" application.log

- -i - Ignores uppercase and lowercase differences.
- -r - Recursively searches directories.
- -n - Displays matching line numbers.
- -v - Displays lines that do not match.
- -c - Counts matching lines.

## grep

Global Regular Expression Print. Searches text or files for lines matching a specified pattern. Commonly used to identify errors, filter logs and extract relevant information.

Example: grep -in "error" application.log

- -i - Ignores uppercase and lowercase differences.
- -r - Recursively searches directories.
- -n - Displays matching line numbers.
- -v - Displays lines that do not match.
- -c - Counts matching lines.

## tr

Translate. Replaces, deletes or compresses individual characters received through standard input. It operates on characters rather than words or regular expressions.

Example: echo "hello" | tr 'a-z' 'A-Z'

Output: HELLO

- -d - Deletes specified characters.
- -s - Replaces consecutive repetitions of specified characters with a single occurrence.
- -c - Complements the specified character set.
- 'a-z' 'A-Z' - Converts lowercase characters to uppercase.

## cut

Extracts specific fields, characters or bytes from each line of a text file or input stream. Useful for simple delimiter-separated data.

Example: cut -d ',' -f 2 data.csv

- -d - Specifies the field delimiter.
- -f - Selects specific fields.
- -c - Selects specific character positions.
- -b - Selects specific byte positions.

## awk

A text-processing and pattern-matching language used to extract columns, filter records, perform calculations and summarize structured or whitespace-separated data.

Example: awk '{print $2}' file.txt

-F - Specifies a field separator.
-v - Assigns a variable before processing begins.
$0 - Represents the entire current line.
$1, $2, etc. - Represent individual fields.
NF - Number of fields in the current record.

## sort

Sorts lines of text alphabetically or according to specified sorting rules.

Example: sort -n numbers.txt

- -n - Sorts numerically.
- -r - Reverses the sorting order.
- -u - Produces unique sorted lines.


## sort

Sorts lines of text alphabetically or according to specified sorting rules.

Example: sort -n numbers.txt

- -n - Sorts numerically.
- -r - Reverses the sorting order.
- -u - Produces unique sorted lines.

## uniq

Removes or identifies adjacent duplicate lines. Usually combined with sort because duplicate lines must be adjacent to be detected.

Example: sort names.txt | uniq -c

- -c - Displays the number of occurrences of each adjacent group.
- -d - Displays duplicated lines only.
- -u - Displays lines that are not repeated in adjacent groups.
- -i - Ignores case differences.

## comm

Compares two sorted text files and identifies lines that are unique to either file or present in both.

Example: comm file1.txt file2.txt

- -1 - Suppresses lines unique to the first file.
- -2 - Suppresses lines unique to the second file.
- -3 - Suppresses lines present in both files.

## rev

Reverses the order of characters within each line of a file or input stream.

Example: `echo "hello" | rev`

Output: olleh

- `rev file.txt` - Reverses the characters on each line of the file.
- If no file is specified, rev reads from standard input.


## jq

A command-line JSON processor used to read, filter, modify and extract information from JSON data.

Example: `jq '.name' data.json`

- -r - Outputs raw strings without JSON quotation marks.
- -c - Produces compact JSON output.
- -s - Combines input JSON values into an array.
- -S - Sorts object keys.
- . - Returns the entire JSON input.
- .field - Extracts a specified property.
- .[] - Iterates through array elements or object values.
- select() - Filters elements based on a condition.


## Pipe (|)

Connects the standard output (stdout) of one command to the standard input (stdin) of another command. Allows multiple commands to work together.

Example: `cat file.txt | grep "error"`

- The output of cat becomes the input of grep.
- Standard error (stderr) is not included in a normal Bash pipe.
- Allows commands to be combined without creating temporary files.


## Output Redirection (>)

Redirects the standard output of a command into a file instead of displaying it in the terminal.

Example: `echo "hello" > file.txt`

- Creates the file if it does not exist.
- Overwrites existing contents of the file.
- 1> - Explicitly redirects standard output.


## Append Redirection (>>)

Redirects the standard output of a command into a file without overwriting its existing contents.

Example: `echo "New entry" >> log.txt`

- Creates the file if it does not exist.
- Appends the output to the end of the file.


## Input Redirection (<)

Redirects the contents of a file into the standard input of a command.

Example: `sort < names.txt`

- Uses the file as input instead of the keyboard.
- Does not modify the original input file.


## Standard Error Redirection (2>)

Redirects standard error (stderr) into a specified file, separately from standard output.

Example: `find . -name '*.txt' 2> errors.txt`

- 2> - Redirects error messages into a file.
- 2>> - Appends error messages to a file.
- 2>&1 - Redirects standard error to the current destination of standard output.


## 2>/dev/null

Redirects standard error to /dev/null, a special Unix device that discards any data written to it.

Example: `find . -name '*.txt' 2>/dev/null`

- 2 - File descriptor for standard error.
- > - Redirection operator.
- /dev/null - Discards the redirected data.

Useful for hiding unwanted error messages, but may also hide important errors.


## tee

Reads standard input and writes it to both standard output and a file. Allows the user to view and save command output simultaneously.

Example: `grep "ERROR" application.log | tee errors.txt`

- -a - Appends output instead of overwriting the file.
- -i - Ignores interrupt signals.


## sha256sum

Calculates the SHA-256 cryptographic hash of a file or input stream. Produces a 256-bit hash represented by 64 hexadecimal characters.

Example: `sha256sum file.txt`

- -c - Verifies hashes against a checksum file.
- -b - Reads files in binary mode.
- -t - Reads files in text mode.
- --quiet - Only displays verification failures when checking hashes.

Can be used to verify file integrity by comparing a calculated hash against a previously recorded trusted hash.


## echo

Displays text or variable values through standard output.

Example: `echo "Hello World"`

- -n - Prevents a trailing newline from being added.
- -e - Enables interpretation of escape characters in Bash.
- -E - Disables interpretation of escape characters in Bash.

When hashing text, the trailing newline affects the resulting hash.

`echo "hello" | sha256sum`

`echo -n "hello" | sha256sum`

These commands produce different hashes.


## printf

Prints formatted text using a specified format string. Provides more control over the output than echo.

Example: `printf '%s\n' "Hello World"`

- %s - Represents a string.
- %d - Represents a decimal integer.
- %f - Represents a floating-point number.
- %x - Represents a hexadecimal number.
- \n - Inserts a newline.
- \t - Inserts a tab.

Unlike echo, printf does not automatically append a newline.


## cut (Hash Extraction)

Can be used to extract the hash from the output of sha256sum by separating it from the filename.

Example: `sha256sum file.txt | cut -d ' ' -f 1`

- -d ' ' - Uses a space as the delimiter.
- -f 1 - Extracts the first field, which contains the hash.

The cut command does not calculate the hash itself.


## jq '@base64d'

A jq filter that decodes Base64-encoded text.

Example: `echo '"aGVsbG8="' | jq -r '@base64d'`

Output: hello

- @base64d - Decodes Base64-encoded text.
- @base64 - Encodes text into Base64.
- -r - Outputs the result without JSON quotation marks.

Base64 is an encoding mechanism, not encryption.


## #!/bin/bash

Known as a shebang. Specifies which interpreter the operating system uses when you run a script directly.

Example:

```bash
#!/bin/bash
echo "Hello World"
```

- #! - Identifies the interpreter directive.
- /bin/bash - Specifies Bash as the interpreter.
- #!/usr/bin/env bash - Locates Bash using the environment's PATH.


## chmod +x file.sh

Adds executable permission to a file, allowing it to be executed as a script or program.

Example: `chmod +x file.sh`

- +x - Adds executable permission.
- -x - Removes executable permission.
- u+x - Adds executable permission specifically for the file owner.
- a+x - Adds executable permission for all permission categories.


## ./file.sh

Executes a script located in the current working directory.

Example: `./file.sh`

- ./ - Specifies the current working directory.
- The file must normally have executable permission.
- The shebang specifies which interpreter should execute the script.

Alternatively, `bash file.sh` executes the script using Bash without requiring executable permission on the script itself.
