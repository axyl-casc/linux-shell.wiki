# Shell Functionality
## Basic Requirements
The user can enter in commands, and after each command is finished processing the user is again asked again. The user may use a built-in command or run an external command. 

## Background Jobs

## Basic I/O redirection

In this shell, the symbols `<` and `>` are used for input and output redirection respectively. This feature allows you to direct the input or output of a command to or from a file, rather than using the default input/output, which is typically the terminal.

### Output Redirection (`>`)

The `>` symbol is used to redirect the output of a command to a file. By default, the output of a command is displayed on the terminal screen. Using `>`, you can save the output to a file.

#### Syntax:

```bash
command > filename
```

- If the file already exists, `>` will **overwrite** the file.
- If the file does not exist, it will be created.

#### Example:

```bash
ls > files_list.txt
```

This command lists the contents of the current directory and saves it to a file called `files_list.txt`.

### Input Redirection (`<`)

The `<` symbol is used to redirect the input of a command from a file instead of the default standard input, which is typically the keyboard.

#### Syntax:

```bash
command < filename
```

#### Example:

```bash
cat < files_list.txt
```

### Summary

- **`>`**: Redirects output to a file (overwrites the file).
- **`<`**: Redirects input from a file.

## Basic Command Pipelines

## Additional Features
### Search Paths
### Signal Handling

# Build-in Commmands
## exit
This will exit the shell, returning to the parent process. 
