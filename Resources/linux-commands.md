# Linux Command Reference

A practical reference to commonly used Linux commands. Examples are illustrative; quote paths and patterns appropriately for your shell, and review commands before running them.

## Navigation

| Command syntax | What it does | Example |
|:--|:--|:--|
| `pwd` | Prints the current working directory. | `pwd` |
| `ls [OPTION]... [PATH]...` | Lists files and directories. | `ls -lah /var/log` |
| `cd [DIRECTORY]` | Changes the current directory. | `cd /etc` |
| `find PATH EXPRESSION` | Walks a directory tree and selects matching entries. | `find . -type d` |

## File and directory management

| Command syntax | What it does | Example |
|:--|:--|:--|
| `mkdir [OPTION]... DIRECTORY...` | Creates directories; `-p` also creates missing parents. | `mkdir -p notes/drafts` |
| `touch [OPTION]... FILE...` | Creates an empty file if absent or updates its timestamps. | `touch notes.md` |
| `cp [OPTION]... SOURCE DEST` | Copies a file or directory; use `-r` for directories. | `cp notes.md notes-copy.md` |
| `mv [OPTION]... SOURCE DEST` | Moves or renames a file or directory. | `mv draft.md notes.md` |
| `rm [OPTION]... FILE...` | Removes files; `-r` removes directory trees. Review paths carefully before using it. | `rm old-notes.txt` |

## Reading files

| Command syntax | What it does | Example |
|:--|:--|:--|
| `cat [OPTION]... [FILE]...` | Writes file contents to standard output. | `cat README.md` |
| `less [FILE]` | Opens an interactive pager for reading text. | `less /var/log/syslog` |
| `head [OPTION]... [FILE]...` | Displays the first lines of a file (10 by default). | `head -n 5 README.md` |
| `tail [OPTION]... [FILE]...` | Displays the last lines; `-f` follows new output. | `tail -n 20 app.log` |
| `file [OPTION]... FILE...` | Reports the type of a file based on its contents and metadata. | `file archive.bin` |

## Searching files

| Command syntax | What it does | Example |
|:--|:--|:--|
| `find PATH EXPRESSION` | Finds files by criteria such as name or type. | `find . -type f -name '*.txt'` |
| `grep [OPTION]... PATTERN [FILE]...` | Searches text for lines matching a pattern. | `grep -n 'error' app.log` |
| `grep -R [OPTION]... PATTERN DIRECTORY` | Searches recursively through files under a directory. | `grep -R -n 'TODO' ./src` |

## Text processing

| Command syntax | What it does | Example |
|:--|:--|:--|
| `sort [OPTION]... [FILE]...` | Sorts lines of text. | `sort names.txt` |
| `uniq [OPTION]... [INPUT [OUTPUT]]` | Reports or removes adjacent repeated lines; sort first when grouping all duplicates. | `sort names.txt \| uniq -c` |
| `wc [OPTION]... [FILE]...` | Counts lines, words, and bytes (or selected measures). | `wc -l access.log` |
| `cut OPTION... [FILE]...` | Extracts selected fields or character positions from each line. | `cut -d: -f1 /etc/passwd` |
| `tr [OPTION]... SET1 [SET2]` | Translates or deletes characters from standard input. | `printf 'hello\n' \| tr 'a-z' 'A-Z'` |
| `sed [OPTION]... SCRIPT [FILE]...` | Processes text streams; scripts can select, transform, or edit lines. | `sed -n '1,5p' README.md` |
| `tee [OPTION]... [FILE]...` | Copies standard input to standard output and one or more files. | `printf 'note\n' \| tee note.txt` |

## Permissions

| Command syntax | What it does | Example |
|:--|:--|:--|
| `chmod [OPTION]... MODE FILE...` | Changes file mode bits, including read, write, and execute permissions. | `chmod 640 private.txt` |
| `chown [OPTION]... [OWNER][:[GROUP]] FILE...` | Changes file owner and/or group; changing ownership commonly requires elevated privileges. | `sudo chown alice:staff shared.txt` |
| `umask [OPTION]... [MODE]` | Displays or sets the mask applied when creating files and directories. | `umask 027` |

## SSH and networking

| Command syntax | What it does | Example |
|:--|:--|:--|
| `ssh [OPTION]... [USER@]HOST` | Opens a secure remote shell; `-p` selects a port. | `ssh -p 2220 user@example.org` |
| `scp [OPTION]... SOURCE... TARGET` | Copies files between hosts over SSH. | `scp report.txt user@example.org:~/` |
| `sftp [OPTION]... [USER@]HOST` | Starts an interactive file-transfer session over SSH. | `sftp user@example.org` |
| `ping [OPTION]... DESTINATION` | Sends network echo requests to test reachability (where permitted). | `ping -c 4 example.org` |
| `curl [OPTION]... URL` | Transfers data to or from a URL. | `curl -I https://example.org` |
| `ip [OPTION] OBJECT COMMAND` | Displays or manages network interfaces, routes, and related settings. | `ip addr show` |

## Encoding and decoding

| Command syntax | What it does | Example |
|:--|:--|:--|
| `base64 [OPTION]... [FILE]` | Encodes input as Base64; `-d` decodes Base64 input. | `printf 'hello' \| base64` |
| `xxd [OPTION]... [FILE]` | Creates a hex dump or converts a hex dump back to binary with `-r`. | `xxd -l 16 image.bin` |
| `od [OPTION]... [FILE]` | Displays file data in octal, hexadecimal, or other formats. | `od -An -tx1 -N16 image.bin` |
| `gzip [OPTION]... [FILE]...` | Compresses files using gzip; `-d` decompresses. | `gzip -k report.txt` |

## Process management

| Command syntax | What it does | Example |
|:--|:--|:--|
| `ps [OPTION]...` | Displays information about running processes. | `ps aux` |
| `top` | Provides an interactive, regularly updated process and resource view. | `top` |
| `kill [OPTION]... PID...` | Sends a signal to a process (default: `TERM`). | `kill 12345` |
| `jobs [OPTION]...` | Lists jobs started by the current shell. | `jobs -l` |
| `bg [JOB_SPEC]...` | Resumes a stopped shell job in the background. | `bg %1` |
| `fg [JOB_SPEC]...` | Brings a shell job to the foreground. | `fg %1` |

## Other useful utilities

| Command syntax | What it does | Example |
|:--|:--|:--|
| `man [OPTION]... PAGE` | Opens the system manual page for a command or topic. | `man grep` |
| `type NAME...` | Describes how the current shell interprets a command name. | `type cd` |
| `history [N]` | Displays commands recorded in the current shell history. | `history 20` |
| `date [OPTION]... [+FORMAT]` | Displays or formats the system date and time. | `date '+%Y-%m-%d'` |
| `xargs [OPTION]... [COMMAND [INITIAL-ARGS]...]` | Builds and runs commands using items read from standard input. | `printf 'a\nb\n' \| xargs -n 1 printf 'item: %s\n'` |
| `env [OPTION]... [NAME=VALUE]... [COMMAND [ARG]...]` | Displays or modifies the environment for a command. | `env LANG=C date` |

Command options and availability can vary between Linux distributions. Use `man COMMAND` or `COMMAND --help` for details on the system you are using.