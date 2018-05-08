To run Fathom as a service on Ubuntu 16.04 or later, first ensure you have the `fathom` binary installed and in your `PATH` somewhere.

File: `/etc/systemd/system/fathom.service`

```
[Unit]
Description=Starts the fathom server
Requires=network.target
After=network.target

[Service]
Type=simple
WorkingDirectory=/path/to/fathom
User=username
Restart=always
ExecStart=fathom server --webroot=/path/to/fathom --port=9000

[Install]
WantedBy=multi-user.target
```

Replace `/path/to/fathom` with the actual path to where you moved your Fathom web files. Change `username` with your Linux username.

Save the file and run `sudo systemctl daemon-reload` to load the changes from disk. 

Then, run `sudo systemctl enable fathom` to start the service whenever the system boots.

### Starting or stopping the Fathom service manually
```
sudo systemctl start fathom
sudo systemctl stop fathom
```