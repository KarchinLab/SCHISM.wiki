### Getting SCHISM

You can download the installation bundle corresponding to the most recent stable release of SCHISM from 

  * <http://karchinlab.org/apps/appSchism.html><br>
  * <https://github.com/Niknafs/SCHISM/releases>

Please make sure that you have all the dependencies listed below on your system. 

Usage example files are available at

  * [Example 1](http://karchinlab.org/~nniknafs/SCHISM-bundle/data/E1.tar.gz) <br>
  * [Example 2](http://karchinlab.org/~nniknafs/SCHISM-bundle/data/E2.tar.gz)


####System-Wide Installation

Next, decompress the tar bundle and install SCHISM by making the call below from your system's command line.

```
tar zxvf SCHISM-0.0.0.tar.gz
cd SCHISM-0.0.0
python setup.py install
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
Finally, a template SCHISM configuration file is included in installation bundle uder `/data`.

#### Local Usage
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
