
The code can be deployed to a Raspberry PI system with the help of the arpi_managment project.
The full installation process is described [here](installation.md)! You can also update an
existing system by deploying the software components from the source code.

You find how to get the source code [here](index.md#getting-the-code)!


## Prerequisites

1. Source code
2. Existing running security system accessible with SSH


## Deployment configuration

The project contains a template file for creating configurations.

[Configuration template on GitHub!](https://github.com/ArPIHomeSecurity/arpi_management/blob/master/install.yaml)


1. Create a copy of the template.
```bash
cp install/install.yaml install/test.yaml
```
2. Update the configuration in the file.
3. Use the new file.
```bash
pipenv run ./install.py --env test {component}
```
The '-e' argument will select the new configuration file.

Configuration file name template: `install/<environment>.yaml`

## Deploying components

```bash
# deploy the backend package
pipenv run ./install.py --env test server --deploy

# deploy the web application
pipenv run ./install.py --env test webapplication
```

The server installer supports several deployment options:

1. Prepare the required Python tools
2. Bootstrap the backend environment
3. Deploy the backend package
4. Perform a clean database installation
5. Restart the dependent services

```bash
# prepare, bootstrap, deploy, and restart
pipenv run ./install.py --env test server \
    --prepare --bootstrap --deploy --restart
```

```bash
# clean installation with deployment and restart
pipenv run ./install.py --env test server \
    --prepare --bootstrap --deploy --clean-install --restart
```
