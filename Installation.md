### Getting SCHISM

You can download the installation bundle corresponding to the most recent stable release of SCHISM from <http://karchinlab.org/apps/appSchism.html>. Please make sure that you have all the dependencies listed below available on your system. 

Next, decompress the tar bundle and install SCHISM by making the call below from your system's command line.

```
python setup.py install
```

Once the installation finishes, you can check whether schism was successfully installed by 

```
python -c "import SCHISM; print SCHISM.__version__"
```
