[22.04 LTS Jammy Jellyfish) EOL April 2027 ](https://ubuntu.com/about/release-cycle)

Day 1 - Sun 19 Jan, 2025
Goal: fresh install of the 22.04 LTS Ubuntu Server on BizoLab1, document installation process, logs, available commands after install.

BizoLab1 - old hardware <br>
[Intel i7-2600K(3.4GHz) 4/8](https://www.intel.com/content/www/us/en/products/sku/52214/intel-core-i72600k-processor-8m-cache-up-to-3-80-ghz/specifications.html) <br>
DDR3 4x4GB (16GB) <br>
Samsung 860 EVO 250 GB <br>
Samsung 860 EVO 250 GB <br>
Samsung 980 1TB <br>
2xLOB 1 Gbps, 2xPCIe 1 Gnps <br>
- [ ] ToDo: Define network strategy (validate ? bond 2x1 Gbps, direct connect to workstation bond 2x1 Gbps)

General guide - [screen-by-screen guide](https://canonical-subiquity.readthedocs-hosted.com/en/latest/tutorial/screen-by-screen.html).

- [ ] Step x - setup boot in bios, place boot media
   - [ ] Guid for creating the usb boot drive

- [ ] Step x - boot, select ''

- [x] Step x - select language (switch between the install and terminal alt+F1, F2)
![Select Language](https://github.com/InDataSight/GrowthPan/blob/main/Linux_Ubuntu_Server_2204_basic_installation_1.png)
![Terminal](https://github.com/InDataSight/GrowthPan/blob/main/Linux_Ubuntu_Server_2204_terminal.jpg)

* Documentation: https://help.ubuntu.com/
* Management: https://landscape.canonical.com/(https://landscape.canonical.com/)
* Support: https://ubuntu.com/advantage(https://ubuntu.com/advantage) -> will open https://ubuntu.com/pro(https://ubuntu.com/pro)

- [ ] what are the commands available at the moment?
   - [ ] compgen -c | sort | less
   - [ ] ls /bin /usr/bin | sort | less
   - [ ] help
   - [ ] man -k


- [ ] Step x - Installer update e.g. from 23.08.01 to 24.10.1 <br>
[Release notes](https://github.com/canonical/subiquity/releases)

- [ ] Step x - Select Keyboard
- [ ] Step x - Select Keyboard
- [ ] Step x - Select type of installation
   - [ ] Ubuntu Server
   - [ ] Ubuntu Server (minimized)
   - [ ] Ubuntu Server
   - [ ] Additional Options (Search for third-party drivers)
- [ ] Network configuration

Day 2 - Sun 20 Jan, 2025
ToDo
- [x] continue to work
- [x] use PIP on LCD
- [ ] test SW raid 0, SW raid 1

Day 3 - Sun 21 Jan, 2025
Always remember, clean drives, setup boot for both, setup root partition ext4 unmounted. <br>
Then setup SW raid, and select md0 as drive.
Good guide for my memory lost : https://www.youtube.com/watch?v=rJzHpc1kQW4&t=205s
Todo
- [x] SW raid 1 installed

hdparm -tT /dev/sda
hdparm -tT /dev/sdb
hdparm -tT /dev/md0
hdparm -tT /dev/nvmen01?

Day 4 - Sun 22 Jan, 2025

Day 5 - Sun 23 Jan, 2025
