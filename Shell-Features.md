# Shell Functionality
## Basic Requirements
The user can enter in commands, and after each command is finished processing the user is again asked again. The user may use a built-in command or run an external command. 

## Background Jobs

In the shell, the `&` symbol is used to run a command in the background. This allows you to continue using the terminal for other tasks while the command runs in the background.

### Running a Command in the Background

By appending `&` to the end of a command, you instruct the shell to execute the command in the background. This frees up your terminal for other work while the process continues to run.

#### Syntax:

```bash
command &
```

#### Example:

```bash
sleep 30 &
```

This command will run `sleep 30` in the background, allowing the terminal to remain usable during the 30-second sleep.

### Viewing Background Processes

After launching a background task, the shell will return a job number and process ID (PID). You can view the list of jobs running in the background using the `jobs` command.

#### Example:

```bash
jobs
```

This will list the currently running background jobs, along with their job number.

## Bringing a Background Task to the Foreground

To bring a background process back to the foreground, you can use the `fg` command followed by the job number.

#### Syntax:

```bash
fg %job_number
```

#### Example:

```bash
fg %1
```

This brings the first background job back to the foreground.

### Suspending and Resuming Jobs

You can suspend a running foreground job by pressing `Ctrl + Z`, which pauses the process. You can then resume it in the background with the `bg` command.

#### Example:

1. Run a command like `sleep 100` (without `&`).
2. Press `Ctrl + Z` to suspend it.
3. Run `bg` to resume it in the background.

#### Commands:
- **jobs**: Lists all background jobs.
- **fg %job_number**: Brings a background job to the foreground.
- **bg %job_number**: Resumes a suspended job in the background.

### Summary

- **`&`**: Runs a command in the background.
- **`jobs`**: Displays the list of current background jobs.
- **`fg`**: Brings a background job to the foreground.
- **`bg`**: Resumes a suspended job in the background.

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
