# LogLens Installation and Setup Guide

This guide explains how to obtain, set up, and run LogLens for the first time. It assumes that you have basic knowledge of CSV files and terminal commands.

For an overview of the program, see the [LogLens README](../README.md).

## Requirements

- Python 3.10 or newer
- Access to a terminal
- The LogLens project files

LogLens uses only the Python standard library. No additional packages or installation through `pip` are required.

## Setup Instructions

### Step 1: Check your Python version

Open a terminal and run:

```bash
python --version
```

Make sure the installed version is Python 3.10 or newer.

Depending on your computer, you may need to use `python3` or `py` instead of `python`. Use the same Python command throughout the following steps.

### Step 2: Download the project files

1. Open the [LogLens repository](https://github.com/Romina-af/Document-Revision---Romina) on GitHub.
2. Click the **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file to a location you can easily access.

### Step 3: Locate the repository root

In your terminal, use the cd command to go to the folder you extracted. This folder is the repository root.

For example:

```bash
cd "path/to/project-folder"
```

Replace `path/to/project-folder` with the actual path to your extracted folder.

The repository root is the main project folder containing `loglens.py`, `README.md`, and the `data` and `docs` folders.

Make sure you are in this folder before running any LogLens commands.

### Step 4: Run LogLens with the sample file

A [sample CSV file](../data/sample_logs.csv) is included in the repository.

To count all records in the sample file, run:

```bash
python loglens.py --file data/sample_logs.csv
```
Expected output:
```text
Records matching ALL: 6
```

To count only records with the `ERROR` log level, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:
```text
Records matching ERROR: 2
```

If your results match the expected outputs, LogLens is working correctly with the sample file.

## Using Your Own CSV File

Before running LogLens with your own CSV file, make sure it contains the following column headers:

- `timestamp`
- `level`
- `message`

The accepted log levels are `INFO`, `WARN`, and `ERROR`. These values must be uppercase.

To count records in your own file, run:

```bash
python loglens.py --file "path/to/your-log.csv"
```

Replace `path/to/your-log.csv` with the actual path to your CSV file.

The `--file` argument is required. The `--level` argument is optional and allows you to filter records by log level. If `--level` is omitted, LogLens counts all records.

To view the available command-line options, run:

```bash
python loglens.py --help
```

For more information, see the [Using LogLens section](../README.md#using-loglens) of the README.


## Troubleshooting

If you have trouble running LogLens, check the following:

- **Python is not recognized:** Make sure Python is installed. Try using `python3` or `py` instead of `python`.
- **Incorrect Python version:** Make sure you are using Python 3.10 or newer.
- **File not found:** Check that you are in the repository root and that the file name and path are correct.
- **Incorrect CSV format:** Make sure your CSV file contains the headers `timestamp`, `level`, and `message`.
- **Invalid log level:** Use `INFO`, `WARN`, or `ERROR` in uppercase.
- **Incorrect command:** Run `python loglens.py --help` to see the available options.

## Data Privacy and Support

LogLens processes CSV files locally. It does not upload, transmit, or store input data outside your computer. It reads the input file without modifying it.

If you still experience problems, you can open an issue on GitHub. Include a clear description of the problem, the command used, and a sanitized, minimal example if necessary.

Do not publicly share private or sensitive log data.
