**Note: you need to have NEURON installed in your system before executing these steps.**

To install NetPyNE-UI through pip run from your terminal:

```
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple netpyne_ui
jupyter nbextension enable --py jupyter_geppetto
jupyter serverextension enable --py jupyter_geppetto
jupyter nbextension enable --py widgetsnbextension
```

Note that NetPyNE-UI is still under development and in alpha-release, the package is therefore only available from testpypi (hence the URL in the command above). While the first line installs locally NetPyNE-UI the next three lines will enable it. In the near future these additional three instructions will not be necessary. Once all the four instructions have executed without errors you can use NetPyNE-UI simply running `NetPyNE-UI` from your designated NetPyNE workspace folder.
The workspace folder is any folder on your disk where you would like NetPyNE to create various files including the log and the python notebooks. 

```
mkdir netpyne-workspace
cd netpyne-workspace
NetPyNE-UI
```

Any model you will export from NetPyNE-UI will end up in this folder. Similarly you will have to put in the workspace folder any model you would like to import into NetPyNE-UI.
Running the `NetPyNE-UI` command will open your default browser at the URL `http://localhost:8888/geppetto` from where you will be able to use NetPyNE-UI. 

Given NetPyNE-UI is still in development and this is just a preview alpha release you might encounter some problems, if that's the case please open an issue on this repo! 
