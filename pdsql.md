```
usage: pdsql [-h] [--sql SQL] [--output OUTPUT]
             [--input-formats [INPUT_FORMATS [INPUT_FORMATS ...]]]
             [--output-format OUTPUT_FORMAT] [--dtypes [DTYPES [DTYPES ...]]]
             input [input ...]

Query a structured file using SQL syntax

positional arguments:
  input                 Input files

optional arguments:
  -h, --help            show this help message and exit
  --sql SQL, -q SQL     SQL query
  --output OUTPUT, -o OUTPUT
                        Output file
  --input-formats [INPUT_FORMATS [INPUT_FORMATS ...]], -f [INPUT_FORMATS [INPUT_FORMATS ...]]
                        A list of input file formats
  --output-format OUTPUT_FORMAT, -F OUTPUT_FORMAT
                        The output file format
  --dtypes [DTYPES [DTYPES ...]], -d [DTYPES [DTYPES ...]]
                        Types of column you want to explicitly define
```

## SQL

[SQLite](http://sqlite.org) syntax is supported.
Use table names `dfn` where `n` is the index of the file you're referring to, starting from 0, i.e.,
the first file will be named `df0`, the second `df1` and so on.
For simplicity, you can use `df` to refer to the fist file as well.

## Input formats

The following input formats are supported at the moment:
* parquet,
* csv (it must contain a header with column names).

## Custom colum types

The types of columns are inferred and, sadly, they **do not have to match the exact types of input file's columns**.
E.g., `int32` type will be interpreted as `int64`.
Since it might make a difference when exporting to, say, parquet, you can define your custom column types with `--dtypes/-d` parameter.
Use the following format: `column=type`, where `type` is a type available in [Numpy](https://docs.scipy.org/doc/numpy/user/basics.types.html).

## Examples

```
# Select a single user form a parquet file (parquet is default)
pdsql users.parquet \
    -q "select * from df where id = 1" \
    -o user1.parquet
```
```
# Select a single user form a CSV file and write to another CSV
pdsql users.csv \
    -q "select * from df where id = 1" \
    -o user1.csv \
    -f csv \
    -F csv
```
```
# Join two files and redefine id column
pdsql users.parquet login_data.parquet \
    -q "select id, name, login_time, success from df0 join df1 using (id)" \
    -o login_and_user_data.parquet
    -d id=int32, success=int8
```