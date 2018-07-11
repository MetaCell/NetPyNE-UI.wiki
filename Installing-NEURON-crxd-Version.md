NetPyNE UI uses the latest version of NEURON with crxd support. Previous versions of NEURON will still work but the RxD functionalities won't be supported.

To install NEURON version 7.6.1crxd on Linux or MacOs run:

```
git clone --branch 7.6.1crxd https://github.com/adamjhn/nrn.git
cd nrn
./build.sh
./configure --without-x --with-nrnpython=python2 --without-paranrn --prefix="/path_where_you_installed_nrn/" --without-iv
make --silent -j4
make --silent install -j4 
export PATH=$PATH:/path_where_you_installed_nrn/x86_64/bin
cd src/nrnpython
python setup.py install"
```

Note that this will install NEURON without iv (not needed for NetPyNE UI) and without parallel support. Note that currently NetPyNE UI uses Python 2 (complete support for Python 3 currently in development) and the instructions above will install the Python 2 version of the NEURON libraries. If you want to customise the instructions above to install different options please refer to the official NEURON documentation.