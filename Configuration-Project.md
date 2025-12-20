# Project Configuration
Navigate to the `RATFF/code` directory.  There are two folders: `zh` and `en`, representing the Chinese and English versions respectively. Choose the one you prefer.

Here, we'll use `en` as an example.

Enter the `en` folder.

## server_api.py
Open `server_api.py` and find code similar to this:
```python
# Server Configuration
HOST = '0.0.0.0'
PORT = 8765
WEB_HOST = '0.0.0.0'
WEB_PORT = 5000
SSL_CERT = '../cert.pem'
SSL_KEY = '../key.pem'
SECURITY_PATH = 'fuck'
SECURITY_PASSWORD_HASH = '6ac3c336e4094835293a3fed8a4b5fedde1b5e2626d9838fed50693bba00af0e'
```
The following explains these parameters:
| Parameter | Description |
|---|---|
| HOST/PORT | The IP address and port where the websocket server starts. |
| WEB_HOST/WEB_PORT | The IP address and port where the Quart server starts. |
| SSL_CERT/SSL_KEY | The path to the certificate key required when the websocket server starts. |
| SECURITY_PATH | The security path for the Quart server. |
| SECURITY_PASSWORD_HASH | The SHA256 hash of the security password for the Quart server (default password is "fuck"). |

Modify the configuration as needed.

There are also two files: `server.py` and `server_web.py`.

They are used for control via the command line and via a web interface, respectively.

Choose the one you prefer.
## server.py
Open `server.py` and find code similar to this:
```python
# Server Configuration
APT_SITE = "http://localhost:5000"  # Server address
API_PATH = "fuck"  # API path
APT_PASSWORD = "fuck"  # Access password
```
The following explains these parameters:
| Parameter | Description |
|---|---|
| API_SITE | Configures the connected Quart server address. | Parameter | Description |
|---|---|
| Server Address (format `http/https://{HOST}:{PORT}`) |
| API_PATH/API_PASSWORD | The security path and password required by the connected server |

All parameters are the same as the corresponding parameters in the `server_api.py` configuration.

Modify as needed.
## server_web.py
Open `server_web.py` and find code similar to this:
```python
WEB_HOST = "0.0.0.0"
WEB_PORT = 8000
API_SITE = 'http://localhost:5000'
SECURITY_PATH = 'fuck'  # Security path
SECURITY_PASSWORD_HASH = '6ac3c336e4094835293a3fed8a4b5fedde1b5e2626d9838fed50693bba00af0e'  # Password hash value
```
The following is a description of these parameters:
| Parameter | Description |
|---|---|
| WEB_HOST/WEB_PORT | The IP address and port where the Quart server runs |
| API_SITE | Configures the address of the connected Quart server (format `http/https://{HOST}:{PORT}`) (must be the same as the configuration in `server_api.py`) |
| SECURITY_PATH | The security path when the Quart server starts (must be the same as the configuration in `server_api.py`) |
| SECURITY_PASSWORD_HASH | The SHA256 hash value of the security password when the Quart server starts (default password is "fuck") (must be the same as the configuration in `server_api.py`) |

Modify as needed.

## client.go
Go back to the previous level and open `client.go`
Find code similar to this:
```go
const (
	HOST string = "127.0.0.1"
	PORT int = 8765
	INSECURESKIPVERIFY bool = true
)
```
The following is a description of these parameters:
| Parameter | Description |
|---|---|
| HOST/PORT | The websocket to connect to | | Server IP address and port (same configuration as in `server_api.py`) |
| INSECURESKIPVERIFY | Whether to skip certificate verification (recommended to set to `false` in production or untrusted environments)

## Downgrading to ws (no certificate and key required)
If you don't need the wss secure protocol, you can consider downgrading to the ws protocol.
### server_api.py
Open `server_api.py` and find the following code:
```python
import ssl
```
Delete it.

Continue to find the following code:
```python
SSL_CERT = '../cert.pem'
SSL_KEY = '../key.pem'
```
Delete it.

Continue to find the following code:
```python
# Server main loop
async def server_loop():
    logging.info("Initializing server")
    logging.info(f"Certificate path: {SSL_CERT}, Key path: {SSL_KEY}")
    
    try:
        ssl_context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
        ssl_context.load_cert_chain(SSL_CERT, SSL_KEY)
        logging.info("SSL certificate loaded successfully")
    except FileNotFoundError:
        logging.error("Certificate file not found")
        exit(1)
    except Exception as e:
        logging.error(f"SSL loading failed: {str(e)}")
        exit(1)

    logging.info(f"Starting server: {HOST}:{PORT}")
    try:
        async with websockets.serve(handle_client, HOST, PORT, ssl=ssl_context):
            logging.info("Server started successfully")
            try:
                quit_event = asyncio.Event()
                await quit_event.wait()
            except KeyboardInterrupt:
                logging.warning("Server interrupted by user")
    except Exception as e:
        logging.error(f"Server startup failed: {str(e)}")
        exit(1)
```
Modify it to:
```python
# Server main loop
async def server_loop():
    logging.info("Initializing server")
    logging.info(f"Starting server: {HOST}:{PORT}")
    try:
        async with websockets.serve(handle_client, HOST, PORT):
            logging.info("Server started successfully")
            try:
                quit_event = asyncio.Event()
                await quit_event.wait()
            except KeyboardInterrupt:
                logging.warning("Server interrupted by user")
    except Exception as e:
        logging.error(f"Server startup failed: {str(e)}")
        exit(1)
```
### client.go
Go back to the previous level, open `client.go`, and find similar code:
```go
import (
	"fmt"
	"github.com/gorilla/websocket"

	"github.com/shirou/gopsutil/v3/cpu"
	"github.com/shirou/gopsutil/v3/disk"
	"github.com/shirou/gopsutil/v3/host"
	"github.com/shirou/gopsutil/v3/mem"
	"github.com/shirou/gopsutil/v3/net"
	"github.com/shirou/gopsutil/v3/process"

	"strings"
	"crypto/tls"
	"time"
	"os"
	"os/exec"
)
```
Delete the line `"crypto/tls"`

Continue to find similar code:
```go
const (
	HOST string = "127.0.0.1"
	PORT int = 8765
	INSECURESKIPVERIFY bool = true
)
```
Delete the line `INSECURESKIPVERIFY bool = true`

Continue to find similar code:
```go
tls_config := &tls.Config{
	InsecureSkipVerify: INSECURESKIPVERIFY,
}
	
dialer := websocket.Dialer{
	TLSClientConfig: tls_config,
}
	
for {
	conn, _, err := dialer.Dial(
		fmt.Sprintf("wss://%s:%d", HOST, PORT),
		nil,
	)
	if err != nil {
		time.Sleep(10 * time.Second)
		continue
	}
```
Change it to:
```go
dialer := websocket.Dialer{}
	
for {
	conn, _, err := dialer.Dial(
		fmt.Sprintf("ws://%s:%d", HOST, PORT),
		nil,
	)
	if err != nil {
		time.Sleep(10 * time.Second)
		continue
	}
```

At this point, you have configured all the project code. Let's move on to the next step!