Query a parquet file.

# Usage

```shell
qpqt [-h] [--columns COLUMNS [COLUMNS ...]]
               [--where WHERE [WHERE ...]]
               input

Retrieve data from parquet file

positional arguments:
  input                 Parquet input file

optional arguments:
  -h, --help            show this help message and exit
  --columns COLUMNS [COLUMNS ...], -c COLUMNS [COLUMNS ...]
                        Columns to select
  --where WHERE [WHERE ...], -w WHERE [WHERE ...]
                        Filtering conditions in format: column=value (no
                        spaces)
```
