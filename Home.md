Welcome to the CoMEt wiki!

You can find how to perform CoMEt on your mutation datasets in this wiki. See pages [[USAGE|usage-page]] and [[EXAMPLES|example-page]] for more details. Before you perform CoMEt, please see the following about requirements and installation instructions.

***

### Requirements ###

CoMEt requires the following Python modules. For each module, the latest version tested with CoMEt is given in parantheses:

1. [NetworkX](https://networkx.github.io/) (1.9.1)
2. [SciPy](http://www.scipy.org/) (0.14.1)
3. [NumPy](http://www.numpy.org/) (1.10).
4. [matplotlib](http://matplotlib.org/) (1.4.2).
5. [Multi-Dendrix](http://github.com/raphael-group/multi-dendrix) [optional].

CoMEt requires [Bower](http://bower.io/) to create web output.

### Setup ###

The C and Fortran extensions must be compiled before running CoMEt. To compile the extensions, run the following commands in your terminal:

    cd comet/
    python setup.py build

This will generate two compiled Python modules -- `comet/cComet.so` and `comet/permute_matrix.so` -- which can be imported directly into Python.


