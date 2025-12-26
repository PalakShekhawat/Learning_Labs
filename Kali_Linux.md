## Enabling copy paste in Kali
UTM already has the option of using SPICE for creating sharing access between VM and OS.<BR>
It just needs to be enabled and suitable libraries need to be downloaded in Kali- `spice-vdagent` and `spice-webdavd` using command `sudo apt install spice-vdagent spice-webdavd -y` and then `reboot`.The `-y` makes sure latest version is installed.
### SPICE 
It stands for Simple Protocol for Independent Computing Environment.<br>
It enables rich VM interactions beyond basic VNC—clipboard sync, file drag-drop, audio, USB redirection.