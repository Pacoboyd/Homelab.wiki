Create a new standard Jail in Freenas

https://doc.freenas.org/11/jails.html#adding-jails

* SSH to Jail to begin the setup, you need to do this via Putty as you will be using nano for config edits
   
1) Enable SSH on Freenas and connect - https://doc.freenas.org/11/services.html#ssh
1) Find the number of the jail that was created earlier: `jls`
1) Execute a shell in the jail: `jexec <Jail #> csh`
1) Update and Upgrade all packages: `pkg update && pkg upgrade`
1) Create a new service account 'flood': `adduser`
1) Accept defaults except for the following: Invite flood into other groups?: `wheel`; Shell: `csh`
1) Install rtorrent, node, and npm: `pkg install rtorrent node npm`
1) Change user to flood service account: `su flood`
1) Change directory to home directory: `cd ~`
1) Clone Flood GIT: `git clone --depth 1 https://github.com/jfurrow/flood`
1) Change directory to flood directory: `cd flood`
1) Install NPM production dependencies: `npm install --production`






