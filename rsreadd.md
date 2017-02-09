Reads documents from a forward index.

# Usage

```shell
rsreadd [-h] [--start [START]] index

positional arguments:
  index                 JSON file of the input index

optional arguments:
  -h, --help            show this help message and exit
  --start [START], -s [START]
                        the document index to start with
```

Once opened, it will print out the first document; you can do the following:

* hit `enter` to go to the **next document**,
* type in an integer number `n` (and hit `enter`) to **skip** `n` documents and print the following one,
* type in `q` (and hit `enter`) **to quit**.