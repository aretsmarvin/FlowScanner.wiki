# Configuration

Copy and rename the `.env.example` file to `.env` and change it's values to your needs.
Do this step, before installation, so the script can import the database to your MySQL server.

# Installation
When all the [[requirements|Requirements]] are installed, the Python requirements for the script can be installed:

```bash
$ python3 Setup.py build
```

```bash
$ sudo python3 Setup.py install
```

Make sure this returns no errors, if it does. Solve this first before continuing.

# Systemd service
If wanted, the script can be installed as a systemd service, to run in the background. Use the following steps to do this:

Create a file: `/etc/systemd/system/FlowScanner.service`, in this file, paste the following content:
```
[Unit]
Description=FlowScanner - Network scanner with NetFlow data
After=network-online.target
Requires=mysql.service

[Service]
WorkingDirectory=/home/ubuntu/FlowScanner
ExecStart=/usr/local/bin/FlowScanner
Restart=always

[Install]
WantedBy=default.target
```
Make sure to set the `WorkingDirectory`, to a folder in where the `.env` file is.
Save the file, and run the following 2 commands:

`sudo systemctl daemon-reload`

`sudo systemctl start FlowScanner.service`

After this the service should be started successfully. To verify this, you can run the following command:

`sudo systemctl status FlowScanner.service`

This should return no errors. If you want the service to run at system startup, run the following command:

`sudo systemctl enable FlowScanner.service`