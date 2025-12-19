# Preparing the Environment
## Installing Languages ​​and Tools
Install [Python 3.10+](https://www.python.org) (included by default on Linux and macOS)

Install [Go 1.11+, Go 1.18+ recommended](https://go.dev/)

Install [openssl](https://github.com/openssl/openssl/wiki/Binaries) (included by default on Linux and macOS) (installation is not necessary if WSS secure communication is not required)

## Configuring the Environment
Configure the Path environment for *Python*, *Go*, and *openssl* (automatically configured by default)

Type *python3*, *pip3*, *go*, and *openssl* in the command line; if no any errors, the configuration is successful.

## Creating a Virtual Environment
### Python
Create a venv:
```bash
python3 -m venv .venv
```
Activate venv on macOS/Linux:
```bash
source .venv/bin/activate
```
Activate the venv on Windows:
```bash
.venv\Scripts\activate.bat
```
### Golang
Create a Go project:
```bash
go mod init your_project
```

## Installing Third-Party Libraries
### Python
Python requires the `quart`, `requests`, `rich`, and `websockets` third-party libraries.
In the venv, use the following command:
```bash
pip3 install quart requests rich websockets
```
Or use:
```bash
pip3 install -r requirements.txt
```
### Golang
Go requires the `github.com/gorilla/websocket`, `github.com/shirou/gopsutil/v3/cpu`, and `github.com/shirou/gopsutil/v3/host` third-party libraries.
In the current project, use the following command:
```bash
go get github.com/gorilla/websocket github.com/shirou/gopsutil/v3/cpu github.com/shirou/gopsutil/v3/host
```

## Configuring Certificates
To enable WSS secure communication, certificates need to be configured. If security is not a major concern and simplicity is preferred, consider using self-signed certificates.
```bash
openssl req -newkey rsa:2048 -nodes -keyout key.pem -x509 -out cert.pem
``` -days 99999 -subj "/CN=localhost"
```
Alternatively, you can downgrade to the ws protocol (which doesn't require a certificate).

Now you have the environment to run the project. Let's move on to the next step!
