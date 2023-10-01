Accessing JuptyerHub from [vscode.dev](https://vscode.dev/), [github.dev](https://github.dev/) or the like requires some special configuration of the JupyterHub application.

* Generate a configuration file for JuptyerHub as defined in the [JupyterHub configuration docs](https://jupyterhub.readthedocs.io/en/stable/tutorial/getting-started/config-basics.html)  
* Ensure the configuration file has the following settings to allow access to JupyterHub from other web applications:
 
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

### Note: 
`'Access-Control-Allow-Private-Network': 'true'` is required only if JupyterHub is running on your local machine