# How to install LogLens
## Things you need

* Python 3.10 or newer

## Getting the program

To get LogLens, find the green "<> Code" button at the top of our GitHub page and click on it, in the dropdown menu click "Download ZIP". Once it's downloaded, extract it to the desired location. The main program exists as the python script `loglens.py`, the remaining included files are documentation related.

## Running a check

To make sure the script runs fine on your system an included example log can be run through the script under `data/sample_logs.csv`. It can be run by navigating to the install directory in your terminal and entering a viable command, such as:

`python loglens.py --file data/sample_logs.csv --level ERROR`

This should return a message indicating the amount of `ERROR` level records, which in the example is 2.

But do take note that you may need to use command `python3` or `py` instead of `python` in this example depending on your installation. Running any of the 3 commands plus `--version` will show the version it is running.

## Problems and fixes

If you run into any issues, contact us directly or open a GitHub issue on our GitHub page with a description of the problem and an example of the issue with no sensitive information included. Make sure to read through the steps carefully.
