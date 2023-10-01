The `Existing JupyterHub Server...` category lists remote [JupyterHub servers](https://jupyterhub.readthedocs.io/en/stable/#) previously connected. You can also use this option to connect to an existing JupyterHub server, for example `http://<ip-address>:<port>/` and paste it in the `Enter the URL of the running JupyterHub Server...` option to connect to the remote JupyterHub server and executed code against your notebook using that server.

Note: You will need your username and password/[API token](https://github.com/microsoft/vscode-jupyter-hub/wiki/Logging-in-with-Username-and-API-token) to authenticate against the JuptyerHub server.

When staring JupyterHub servers, be sure to add the following configuration settings into the JupyterHub config file:
```jsonc
origin = '*'
c.Spawner.args = [f'--NotebookApp.allow_origin={origin}']
c.JupyterHub.tornado_settings = {
    'headers': {
        'Access-Control-Allow-Origin': origin,
        'Access-Control-Allow-Private-Network': 'true', 
    },
}
```
For more information on this check the following links:  
* [Connecting-to-JupyterHub-from-vscode.dev](https://github.com/microsoft/vscode-jupyter-hub/wiki/Connecting-to-JupyterHub-from-vscode.dev)  
* [JupyterHub Configuration](https://jupyterhub.readthedocs.io/en/stable/tutorial/getting-started/config-basics.html)


Once connected, all Jupyter KernelSpecs and active Jupyter sessions will appear on this list.

You can start a new Jupyter session from the server's kernelspec by:
1. Running the `Notebook: Select Notebook Kernel` command
2. Choose `Select Another Kernel`
3. Choose `Existing JupyterHub Server...`
4. Select your server

![jupyterHubPreview](https://github.com/microsoft/vscode-jupyter-hub/assets/1948812/0fadd80c-3455-4408-8be9-8c6441809654)
