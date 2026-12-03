# Set up LogLens and check your first run

Use the included sample to check your setup before choosing a log of your own.

## 1. Check Python

In a terminal, run

```bash
python --version
```

You need Python 3.10 or newer. If the terminal cannot find `python`, try `python3 --version` or `py --version`. Use the launcher that reports a supported version in every command below. If none does, install Python 3.10 or newer before continuing. LogLens uses only the Python standard library, so there are no additional packages to install.

## 2. Open the project folder

1. On the repository's GitHub page, select **Code** and then **Download ZIP**.
2. Extract the ZIP and open the folder that contains `loglens.py`. You should also see a `data` folder beside the script.
3. Open a terminal in that folder, or use `cd` in your existing terminal to move there. This folder is the repository root.

## 3. Verify the sample count

From the repository root, run

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output

```text
Records matching ALL: 6
```

The sample contains six records across all levels. Once your count matches, follow [Count records in your own CSV](../README.md#count-records-in-your-own-csv) to select a different file or filter by level.

## Troubleshooting

- **Python cannot open `loglens.py`.** Check that your terminal is in the extracted folder containing the script.
- **LogLens reports `File not found`.** Check the path after `--file`. For the sample, look for `sample_logs.csv` inside the `data` folder. Relative paths start from your terminal's current folder.
- **LogLens reports missing CSV columns.** Check the header row for `timestamp`, `level`, and `message`. Match the spelling and lowercase letters exactly.
- **LogLens reports an invalid level.** Use one of the uppercase choices for `--level` — `INFO`, `WARN`, or `ERROR`.

If you open a public issue, describe the error and the command you ran, removing private details from paths and messages. If the problem requires example data, share only the few made-up rows needed to reproduce it. Keep the original log private.
