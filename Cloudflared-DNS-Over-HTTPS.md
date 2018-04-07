ARM architecture (Raspberry Pi)
Here we are downloading the precompiled binary and copying it to the /usr/local/bin/ directory to allow execution by the cloudflared user. Proceed to run the binary with the -v flag to check it is all working.

`wget https://bin.equinox.io/c/VdrWdbjqyF/cloudflared-stable-linux-arm.tgz`

`tar -xvzf cloudflared-stable-linux-arm.tgz`

`cp ./cloudflared /usr/local/bin`

`chmod +x /usr/local/bin/cloudflared`

`cloudflared -v`