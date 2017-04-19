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