ARM architecture (Raspberry Pi)
Here we are downloading the precompiled binary and copying it to the /usr/local/bin/ directory to allow execution by the cloudflared user. Proceed to run the binary with the -v flag to check it is all working.
```wget https://bin.equinox.io/c/VdrWdbjqyF/cloudflared-stable-linux-arm.tgz
tar -xvzf cloudflared-stable-linux-arm.tgz
cp ./cloudflared /usr/local/bin
chmod +x /usr/local/bin/cloudflared
cloudflared -v
```

Create a cloudflared user to run the daemon.

```
sudo useradd -s /usr/sbin/nologin -r -M cloudflared
```

Create a configuration file at `/etc/default/cloudflared` with the following options.
```# Commandline args for cloudflared
CLOUDFLARED_OPTS=--port 5053 --upstream https://1.1.1.1/dns-query --upstream https://1.0.0.1/dns-query
```

Update the permissions for the configuration file to allow access for the cloudflared user
```
sudo chown cloudflared:cloudflared /etc/default/cloudflared
```

Create a systemd script at `/lib/systemd/system/cloudflared.service` to create the cloudflared service with the following content

```
[Unit]
Description=cloudflared DNS over HTTPS proxy
After=syslog.target network-online.target

[Service]
Type=simple
User=cloudflared
EnvironmentFile=/etc/default/cloudflared
ExecStart=/usr/local/bin/cloudflared proxy-dns $CLOUDFLARED_OPTS
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```

Enable the systemd service to run on startup, then start the service and check its status.
```
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
sudo systemctl status cloudflared
```

Test using DIG and look for a valid response
```
dig @127.0.0.1 -p 5053 google.com
```