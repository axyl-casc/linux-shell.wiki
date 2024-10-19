
# Wiki Documentation: Coding Standards and Error Reporting for Our Project

## Code Formatting

Our team has agreed upon specific coding standards to maintain code consistency, readability, and maintainability throughout the project. This section outlines the standards we follow for code formatting.

1. **Indentation**:  
   - We use **4 spaces per tab** for indentation throughout the project.  
   - **No trailing whitespace** should be left at the end of any line.  

2. **Braces and Block Structures**:  
   - Place the opening brace `{` on the same line as the control statement.
   - Example:  
     ```c
     if (condition) {
         // Code block
     }
     ```
    - Unless there is only one line.
    - Example: 
     ```c
     if (condition)
         // Code line
     ```
 

3. **Line Length**:  
   - Try to keep lines to **80 characters** to maintain code readability, especially for terminal use.

4. **Function Definitions**:  
   - Functions must follow the format:  
     ```c
     return_type function_name(parameters){
         // function body
     }
     ```

5. **Commenting and Documentation**:
   - Use `/** ... */` for function documentation, explaining its purpose, parameters, and return values.
   - Inline comments are encouraged where the logic is non-obvious, using `//`.

6. **Naming Conventions**:
   - **Variables and functions**: Use **snake_case** for names, e.g., `process_command()`.
   - **Constants**: Use **ALL_CAPS_WITH_UNDERSCORES**.

### Reference  
Our coding standards are aligned with the [Linux Kernel Coding Style](https://www.kernel.org/doc/html/v4.10/process/coding-style.html), with minor adjustments for team preferences, such as the use of 4-space tabs instead of 8 and same line function curly braces.

---

## Error Reporting

All errors in our project will be reported using the `print_error` function to ensure consistency and clarity. Each error message must follow the format:

```
[file where error occurred]: [description of error]
```

### Example Usage

```c
print_error("utils.c: command not found in PATH");
```



