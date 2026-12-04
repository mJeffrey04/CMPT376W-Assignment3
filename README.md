# LogLens - count all your log entries fast

LogLens is a really simple program that tallies entries in your CSV logs. It is useful for technical people who work with CSV log files often, like students or interns. Runs as an entirely local script so your data is always 100% secure.

## Requirements

Python 3.10 or later must be installed on the operating computer. Can check if any applicable versions are installed already by running `python --version`, `python3 --version`, or `py --version`, which all may point to different installations.
Downloads can be found at https://www.python.org/downloads/


## Get started

Download the program's zip file from the project's GitHub page, then we suggest test the script against the provided example CSV. Further details regarding setup can be found in docs/INSTALL.md in the repository.

## Using the program

Once the script is unzipped, navigate in your terminal to the folder it sits in and you'll be able to use the script as shown below:

`python loglens.py --file "(CSV log file path)" --level (INFO / WARN / ERROR)`

Do note, depending on your installation, the terminal command `python` may not point to an applicable version. Other likely commands include `python3` and `py`. Running any of the 3 commands plus `--version` will show the version it is running.

The script scans your log and tallies the number of entries that fall under the given `--level` filter (defaulting to all entries when no `--level` is supplied). You will be returned a number once the script is finished. The script does not modify the input CSV in any way, so it may be run on production files without worrying about any side effects.

To see a list of valid options, run:

`python loglens.py --help`

## Input format

The input should be a `.csv` file. Accepted log levels are `INFO`, `WARN`, and `ERROR` (uppercase). An example log is included in this repository under `data/sample_logs.csv`.

## Questions

If you run into any issues with the script, contact us directly or create an issue  under ‘issues > new issue’ on our GitHub page with details and examples of the problem, omitting any sensitive details.
