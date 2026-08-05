# Linux Basics

## Users in Linux

### 1. Regular User

A regular user has access only to their own files and directories.

### 2. Root User (Super User)

A root user has complete access to the entire file system and can perform administrative tasks.

### sudo

Allows a regular user to execute commands with root (administrator) privileges.

Example:

sudo apt update

### sudo su

Switches to the root user.

> **Note:** It is generally recommended to use `sudo` instead of `sudo su` whenever possible.

# Linux Commands

## pwd

Displays the current working directory.

## ls

Lists files and directories.

Example:

ls

ls -la

## ls -R

Lists all files and directories recursively.

## ls -a

Lists all files, including hidden files.

## ls -t

Lists files sorted by recently modified.

## ls -r

Lists files in reverse order.

## ls -lart

Lists all files in long format, including hidden files, sorted by oldest modified first.

## cd

Changes the current directory.

Example:

cd Documents

## mkdir

Creates a new directory.

Example:

mkdir cyber

## touch

Creates a file.

Example:

touch notes.txt

## touch .filename

Creates a hidden file.

Example:

touch .secret

## cat

Displays the contents of a file.

Example:

cat notes.txt

## cp

Copies a file or directory.

Example:

cp notes.txt backup/

## mv

Moves or renames a file or directory.

Example:

mv notes.txt Documents/

## history

Displays previously executed commands.

## top

Displays running processes and system resource usage in real time.

> Press **q** to exit.

## echo

Prints text or variable values to the terminal.

Example:

echo "Hello Linux"

echo $HOME

## chmod

Changes file or directory permissions.

Example:

chmod +x script.sh

## kill

Terminates a running process using its Process ID (PID).

Example:

kill 1234

## whoami

Prints your current username.

## ps

Displays information about running processes.

## find

Used to locate files within the file system.

Example:

find ~ -name doc.txt

## Uname -a

To see details about the operating system, kernel version, and architecture.

## Uname

To see the name operating system.

## clang file.c -o file

create a platform for complier to run code
