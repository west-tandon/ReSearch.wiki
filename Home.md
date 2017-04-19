_**ReSearch**_ is a set of research tools for _Text Search_ and _Information Retrieval_.

# Dependencies



# Installation

Aside from being a Python package, ReSearch can be installed as a standalone set of command-line programs.

## Library

To use ReSearch in your project, use your instance of **Python 3** to execute `setup.py`:

```shell
python setup.py install [--user]
```

## Standalone

### Install Conda

If you do not have Conda installed, you can use Miniconda in a few quick steps:
```shell
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

Note that in order to use the provided `Makefile`, you will need `conda` on your `$PATH`,
therefore, it is recommended to answer **yes** at the following step:
```
Do you wish the installer to prepend the Miniconda3 install location
to PATH in your /home/michal/.bashrc ? [yes|no]
[no] >>> yes
```
However, you can do it in a number of ways, and you're free to choose the one that fits you best.

You will have to enable `conda-forge` channel to resolve all dependencies.

```shell
conda config --add channels conda-forge
```

### ReSearch CLI installation

To install the set of command-line tools, run:

```shell
make
make install # you'll need root access for this one
```

The files will be in `/opt/research` and the executable scripts will be copied to `/usr/local/bin`.

# Command-line Tools

Below, we present the list of the available command-line tools in the package:
* [`pdsql`](https://github.com/west-tandon/ReSearch/wiki/pdsql),
* [`qpqt`](https://github.com/west-tandon/ReSearch/wiki/qpqt),
* [`rspeek`](https://github.com/west-tandon/ReSearch/wiki/rspeek),
* [`rsreadd`](https://github.com/west-tandon/ReSearch/wiki/rsreadd),
* `rsflip`.