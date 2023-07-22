
## Environment Variables in the Codebase

Environment variables play a significant role in the CVTool codebase. We can use them to configure certain parametsers and communicate with the system environment. This wiki page provides information on the environment variables used and instructions on how to set them on various operating systems.

## Table of Contents
1. [Environment Variables Used in the CVTool](#environment-variables-used-in-the-codebase)
2. [Setting Environment Variables on Different Operating Systems](#setting-environment-variables-on-different-operating-systems)
   - [Windows](#windows)
   - [macOS and Linux](#macos-and-linux)



## Environment Variables Used in the Codebase
1. `cmor_username`: Stores the Git username used for authentication during Git operations.
2. `cmor_email`: Stores the Git email address associated with the Git username.

## Setting Environment Variables on Different Operating Systems

### Windows
To set environment variables on Windows:

1. **Using Command Prompt (cmd.exe)**:

   ```
   set cmor_username=your_username
   set cmor_email=your_email@example.com
   ```

2. **Using PowerShell**:

   ```
   $env:cmor_username = "your_username"
   $env:cmor_email = "your_email@example.com"
   ```

3. **Permanent Environment Variables**:

   To set permanent environment variables on Windows, use the "Environment Variables" dialog:
   
   - Press `Win + S` and search for "Environment Variables."
   - Click "Edit the system environment variables."
   - In the "System Properties" dialog, click "Environment Variables..."
   - Under "User variables," click "New" to add a new environment variable.
   - Enter the variable name (e.g., `cmor_username`) and its value (e.g., `your_username`).
   - Click "OK" to save the changes.

### macOS and Linux
To set environment variables on macOS and Linux, open a terminal and use the following commands:

1. **Temporary Environment Variables**:

   ```
   export cmor_username=your_username
   export cmor_email=your_email@example.com
   ```

   These commands set the environment variables temporarily for the current terminal session.

2. **Permanent Environment Variables**:

   To set permanent environment variables on macOS and Linux, add the `export` commands to your shell configuration file (e.g., `~/.bashrc`, `~/.bash_profile`, or `~/.zshrc`):

   ```
   echo 'export cmor_username=your_username' >> ~/.bashrc
   echo 'export cmor_email=your_email@example.com' >> ~/.bashrc
   ```

   Remember to restart your terminal or run `source ~/.bashrc` to apply the changes.

