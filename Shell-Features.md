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

In the shell, the `|` symbol (pipe) is used to create pipelines, which allow the output of one command to be used as the input for another. This is a powerful way to chain commands together to perform complex tasks.

### Using a Pipe (`|`)

The pipe operator (`|`) connects the output of one command directly to the input of another command. This allows you to process data in stages, where the output of one command is filtered or manipulated by the next.

#### Syntax:

```bash
command1 | command2
```

#### Example:

```bash
ls -l | grep ".txt"
```

This command lists all files in the current directory (`ls -l`), and then filters the output to show only `.txt` files using `grep ".txt"`.

### Chaining Multiple Commands with Pipes

You can chain multiple commands together using pipes to create more complex workflows.

#### Example:

```bash
cat file.txt | grep "error" | sort | uniq
```

This command performs the following operations in sequence:
1. **`cat file.txt`**: Reads the contents of `file.txt`.
2. **`grep "error"`**: Filters lines containing the word "error".
3. **`sort`**: Sorts the filtered lines.
4. **`uniq`**: Removes duplicate lines.

The output is a sorted list of unique lines that contain the word "error".

### Using Pipes with Standard Input and Output

Pipes connect the **standard output** of one command to the **standard input** of another. This allows for flexible data manipulation, as almost any command that reads from standard input and writes to standard output can be part of a pipeline.

#### Example:

```bash
ps aux | sort -nrk 3 | head -n 5
```

This command pipeline does the following:
1. **`ps aux`**: Lists all running processes.
2. **`sort -nrk 3`**: Sorts the processes by their CPU usage (column 3), in descending order.
3. **`head -n 5`**: Displays the top 5 processes with the highest CPU usage.

### Summary

- **`|`**: The pipe operator connects the output of one command to the input of another.
- Pipes allow you to chain multiple commands together, enabling complex data processing in a single command line.

Pipelines are a key feature of Unix-like systems, allowing efficient and modular handling of data between commands.

## Additional Features
### Search Paths
### Signal Handling

# Build-in Commmands
## exit
This will exit the shell, returning to the parent process. 
