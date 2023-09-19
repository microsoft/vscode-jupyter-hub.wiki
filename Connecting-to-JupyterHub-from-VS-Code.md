The `Existing JupyterHub Server...` category lists remote [JupyterHub servers](https://jupyterhub.readthedocs.io/en/stable/#) previously connected. You can also use this option to connect to an existing JupyterHub server, for example `http://<ip-address>:<port>/` and paste it in the `Enter the URL of the running JupyterHub Server...` option to connect to the remote JupyterHub server and executed code against your notebook using that server.

Note: You will need your username and password/[API token](https://github.com/microsoft/vscode-jupyter-hub/wiki/Logging-in-with-Username-and-API-token) to authenticate against the JuptyerHub server.

When staring JupyterHub servers, be sure to:
1. Allow all origins in the config, which allows the Jupyter server to be accessed externally  
    Ensure the setting `c.Spawner.args = ['--NotebookApp.allow_origin=*']` is initialized in the [JupyterHub config](https://jupyterhub.readthedocs.io/en/stable/tutorial/getting-started/config-basics.html).     
    See here for more information on [configuring JupyterHub](https://jupyterhub.readthedocs.io/en/stable/tutorial/getting-started/config-basics.html).

Once connected, all Jupyter KernelSpecs and active Jupyter sessions will appear on this list.

You can start a new Jupyter session from the server's kernelspec by:
1. Running the `Notebook: Select Notebook Kernel` command
2. Choose `Select Another Kernel`
3. Choose `Existing JupyterHub Server...`
4. Select your server

![jupyterHubPreview](https://github.com/microsoft/vscode-jupyter-hub/assets/1948812/0fadd80c-3455-4408-8be9-8c6441809654)
