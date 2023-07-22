
# How to Install or Clone All Libraries in a Conda Environment (CMOR)

This wiki page provides instructions on how to install or clone all the libraries in a Conda environment named CMOR. By following these steps, you can recreate the same environment on another machine or share it with others.

## Prerequisites

1. **Anaconda or Miniconda**: Make sure you have Anaconda or Miniconda installed on your system. If you don't have it, download and install the appropriate version from the official [Anaconda website](https://www.anaconda.com/products/individual) or [Miniconda website](https://docs.conda.io/en/latest/miniconda.html).

## Step 1: Activate the CMOR Environment

Open a terminal or command prompt and activate the CMOR environment using the following command:

```bash
conda activate CMOR
```

## Step 2: Export the Environment

To create a specification file that lists all the libraries and their versions in the CMOR environment, run the following command:

```bash
conda env export > cmor_environment.yml
```

This will create a file named `cmor_environment.yml` in the current directory.

## Step 3: Clone the Environment (on the same machine)

If you want to clone the CMOR environment on the same machine or another Conda environment, you can use the following command:

```bash
conda env create --file cmor_environment.yml
```

This will create a new environment with the same name (CMOR) and install all the libraries listed in the `cmor_environment.yml` file.

## Step 4: Share the Environment (on a different machine)

If you want to share the CMOR environment with others or on a different machine, you can follow these steps:

1. Copy the `cmor_environment.yml` file to the target machine.

2. Open a terminal or command prompt on the target machine and navigate to the directory where you placed the `cmor_environment.yml` file.

3. Run the following command to create the CMOR environment:

```bash
conda env create --file cmor_environment.yml
```

This will create a new environment with the name CMOR and install all the libraries listed in the `cmor_environment.yml` file.

## Step 5: Verify the Environment

To verify that the CMOR environment was created successfully and all libraries are installed, you can use the following command:

```bash
conda activate CMOR
conda list
```

This will show a list of all the installed libraries and their versions in the CMOR environment.

