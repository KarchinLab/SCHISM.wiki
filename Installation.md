### Getting SCHISM

You can download the installation bundle corresponding to the most recent stable release of SCHISM from <http://karchinlab.org/apps/appSchism.html>. Please make sure that you have all the dependencies listed below on your system. 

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
The above command should print out the SCHISM version you have installed.

[should we instruct them about copying the schism master script to the binaries directory?]

### Dependencies
* numpy >= 1.7.1
* scipy >= 0.12.0
* matplotlib >= 1.2.0
* PyYAML >= 3.11 
* python-igraph >= 0.7.0 (required for consensus tree visualization)
