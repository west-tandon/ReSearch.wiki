_**ReSearch**_ is a set of research tools for _Text Search_ and _Information Retrieval_.

# Installation

Aside from being a Python package, ReSearch can be installed as a standalone set of command-line programs.

## Library

To use ReSearch in your project, use your instance of **Python 3** to execute `setup.py`:

```shell
python setup.py install [--user]
```

## Standalone

To install the set of command-line tools, run:

```shell
make
make install # you'll need root access for this one
```

The files will be in `/opt/research` and the executable scripts will be copied to `/usr/local/bin`.

# Command-line Tools

Below, we present the list of the available command-line tools in the package:
* [`rspeek`](https://github.com/west-tandon/ReSearch/wiki/rspeek),
* [`rsreadd`](https://github.com/west-tandon/ReSearch/wiki/rsreadd),
* `rsflip`.