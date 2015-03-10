### Getting SCHISM

You can download the installation bundle corresponding to the most recent stable release of SCHISM from 

  * <http://karchinlab.org/apps/appSchism.html><br>
  * <https://github.com/Niknafs/SCHISM/releases>

Please make sure that you have all the dependencies listed [below](Installation#dependencies) on your system. 

Usage example files are available at:

  * [Example 1](http://karchinlab.org/apps/schism/examples/E1.tar.gz) <br>
  * [Example 2](http://karchinlab.org/apps/schism/examples/E2.tar.gz)


###System-Wide Installation

You can install SCHISM by making the call below from your system's command line.

```
pip install SCHISM-0.0.0.tar.gz
```
Once the installation finishes, you can confirm that schism was successfully installed by calling:
```
python -c "import SCHISM; print SCHISM.__version__"
```
from your command line. The above command should print out the SCHISM version you have installed.

The `runSchism` master script should be available on your system path. You can verify this by calling:
```
which runSchism
runSchism --help
```
Finally, a template SCHISM configuration file is included in installation tar ball uder `/data`.

### Local Usage
Decompress the installation bundle in a desired destination directory. Make sure that destination directory is present on your system's `PATH`. Then, you can call 
```
runSchism --help
```
As mentioned above, a template SCHISM configuration file is included in installation bundle uder `/data`.

### Dependencies
* numpy >= 1.7.1
* scipy >= 0.12.0
* matplotlib >= 1.2.0
* PyYAML >= 3.11 
* python-igraph >= 0.7.0 (required for consensus tree visualization)

Please note that using the command suggested for system-wide installation ensures that all the above dependencies are available on your system, with the exception of python-igraph.

To install python-igraph, please install the directions <a href="https://gist.github.com/Niknafs/6b50d9df9d5396a2e92e">here</a> which will walk you through installation of `Cairo`, 'Pycairo` and the `C` igraph core.
<!---
However, the plot functionality of igraph requires `Cairo` library and `Pycairo` python package. More details can be found <a href="https://gist.github.com/Niknafs/6b50d9df9d5396a2e92e">here</a>.
-->
Disclaimer: If your system does not meet the requirements for neither numpy nor scipy, the `pip install` command will fail due to installation dependency of scipy on numpy (known issue <a href="https://github.com/pypa/pip/issues/25">here</a>). In this case, a work-around is to `pip install` numpy first and then proceed to SCHISM installation.