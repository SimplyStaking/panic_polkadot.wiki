This guide assumes that you have Node.js, npm, Python, Docker and Docker-Compose installed. Also, if you are running on Ubuntu, please make sure you have all your permissions set.

## Install and Setup the Polkadot API Server

Make sure that your nodes are running with the following flags

`--pruning=archive --ws-port=9944 --ws-external` `--rpc-cors=all`

As of v0.7.10, the Validator must be run with these flags instead:

`--pruning=archive --ws-port=9944 --unsafe-ws-external` `--rpc-cors=all`

The next step is to clone the repository and navigate into the project directory:

```bash
git clone https://github.com/SimplyVC/polkadot_api_server   # use sudo in linux if necessary
cd polkadot_api_server
```

Start the API server setup process using these commands:

```bash
pipenv sync                      # use sudo in linux if necessary
pipenv run python run_setup.py   # use sudo in linux if necessary
```

The next step is to run the API. This can be done by first building the docker image, and then running it inside a docker container:

```bash
docker build -t simplyvc/polkadot_api_server:1.23.1 .
docker run -p 3000:3000 -v ./config:/opt/polkadot_api_server/config:ro -d simplyvc/polkadot_api_server:1.23.1
```

The last command above will run the API server on port 3000, this can be modified by replacing `3000:3000` with `<CUSTOM_PORT>:3000`

If you wish to make sure that the API is running, the following should return `{"result":"pong"}`:

`curl -X GET http://localhost:3000/api/pingApi`

If you wish to check the API's connection to a node, you can run the following for some node `<NODE>`:

`curl -X GET http://localhost:3000/api/pingNode?websocket=ws://<NODE>:9944`

## Install and Setup the alerter, UI, Mongo and Redis

Clone the panic_polkadot repository and navigate into the directory:

```bash
git clone https://github.com/SimplyVC/panic_polkadot   # use sudo in linux if necessary
cd panic_polkadot
```

The next thing you need to do is set-up the UI. Since the UI server is an HTTPS server, you need to supply an SSL certificate signed by a certificate authority. The SSL certificate (cert.pem) and the key (key.pem) should be inputted in the `panic_polkadot/src/web/ui/certificates` folder, and they should replace the existing dummy files. Note that these dummy files were given because the UI server won't start without them, however, for maximum security these must be replaced.

To prevent malicious access to infrastructure details stored in the web UI, the UI can only be accessed via authentication credentials. These credentials can be defined by running the `run_ui_setup.py` setup script in the project directory:

```shell
pipenv sync                         # use sudo in linux if necessary
pipenv run python run_ui_setup.py   # use sudo in linux if necessary
# If multiple versions of Python are installed, the python executable may be `python3.6`, `python3.7`, etc.
```

The UI uses session-based authentication, as a result, during the setup process, the user will also be asked to enter a cookie secret. A cookie secret is a string which is used by the UI server to sign the cookie stored in the browser to avoid tampering.
The setup process above will place a config file named `user_config_ui.ini` into the `panic_polkadot/config` folder containing the UI authentication details. Note that the password is hashed inside the config for maximum security, hence if you would like to change your password, please use the `panic_polkadot/run_util_change_ui_auth_pass.py` util. If you want to change the username and cookie secret, we suggest re-running the `run_ui_setup.py` script. The UI server is able to detect such changes and log out each incorrectly authenticated user automatically, so you do not have to restart the UI server.

Build the UI, mongodb and Redis docker images and run them in a separate container using `docker-compose`:

```bash
docker-compose up --build -d ui redis mongo
```

To confirm that all components are running (UI, mongodb, redis) please use this command:

`docker ps`

Note that:
* By default the UI will run on port 9000, MongoDB on port 27017, and Redis on port 6379. These can be modified from the `.env` file in the project directory

You can now set-up the alerter using the `Settings&rightarrow;Main`, `Settings&rightarrow;Nodes` and `Settings&rightarrow;Repos` pages in the UI, whereby each page will create a respective config. Please use the pages in the order they were mentioned.

The next step is to build the alerter container and run it using `docker-compose`:

```bash
docker-compose up --build -d alerter
```

To confirm that the alerter is running please use this command:

`docker ps`

**Note**: If you change the configs again, please restart the alerter so that it detects the new configs using this command:

`docker-compose restart alerter`