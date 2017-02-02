# Overview

Displays sequences of values from one or multiple files line by line, according to a specified encoding.

# Usage

```shell
rspeek [-h] [--output [OUTPUT]] [--delimiter DELIMITER]
               format [input [input ...]]

Decode list of byte-encoded values and display them in consecutive lines.

positional arguments:
  format
  input

optional arguments:
  -h, --help            show this help message and exit
  --output [OUTPUT], -o [OUTPUT]
  --delimiter DELIMITER, -d DELIMITER
```

# Formats

### s|S

UTF-8 decoded, new line as delimiter. Case-insensitive.

### d|D

IEEE 754 double precision format. `d` for little-endian, `D` for big-endian.

### v|V

[Variable byte encoding](http://nlp.stanford.edu/IR-book/html/htmledition/variable-byte-codes-1.html). Case-insensitive.