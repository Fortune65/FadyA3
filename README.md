# LogLens

LogLens counts records in a CSV log file. Use it to find the total number of records or count those with a particular log level. It reads the file locally and leaves its contents unchanged. A count tells you how often a level appears. To investigate the cause of an error, read the corresponding messages in your log.

## Try the sample

You need Python 3.10 or newer and the project files. For help getting the files or checking your Python version, follow the [setup guide](docs/INSTALL.md).

Open a terminal in the repository root, the folder containing `loglens.py`. Run this command to count error records in the [sample CSV](data/sample_logs.csv). If your Python launcher is `python3` or `py`, use it in place of `python`.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output

```text
Records matching ERROR: 2
```

## Count records in your own CSV

1. Check that the first row includes the headers `timestamp`, `level`, and `message`, spelled exactly as shown.
2. Replace `data/sample_logs.csv` in the command with the path to your CSV. Put quotes around a path that contains spaces.
3. Choose what to count. Use `--level INFO`, `--level WARN`, or `--level ERROR` to count matching records. Omit `--level` and its value to count every record.

For a list of command options, run

```bash
python loglens.py --help
```

If a command fails, see [troubleshooting common errors](docs/INSTALL.md#troubleshooting).
