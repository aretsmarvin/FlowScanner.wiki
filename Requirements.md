For FlowScanner to run, there are some requirements:

# IMPORTANT
* The script requires [Python](https://www.python.org/) 3.10 (or higher), any older version will not work!
* [Nmap](https://nmap.org/) - The script uses Nmap to perform the scans. Installation of Nmap using snap, can cause **issues** with the NSE scripts. So it is recommended to install Nmap using apt (on Ubuntu), or Pacman (on Arch).
* After the Nmap scans are done, results are imported in [IVRE rocks](https://ivre.rocks/). An running installation of IVRE is required. Following the [installation manual](https://doc.ivre.rocks/en/latest/install/fast-install-and-first-run.html) of IVRE is enough.
* A running MySQL database, to do so:
   * `sudo apt install mysql-server`
   * `sudo mysql` 
   * `CREATE DATABASE FILL_IN_DATABASE_NAME_HERE;`
   * `CREATE USER 'FILL_IN_DATABASE_USER_HERE'@'localhost' IDENTIFIED  BY 'FILL_IN_A_PASSWORD_HERE'; `
   * `GRANT ALL ON FILL_IN_DATABASE_NAME_HERE.* to 'FILL_IN_DATABASE_USER_HERE'@'localhost';`
   * `FLUSH PRIVILEGES;`
   * `exit` 

# Optional (but recommended)
In order to get the included Nmap expansion [scripts](https://github.com/aretsmarvin/FlowScanner/tree/main/Files/Scripts) to work, the following tools need to be installed on the system:
* [Nuclei](https://github.com/projectdiscovery/nuclei)
   * For Nuclei [Go (lang)](https://go.dev/) is required on the system.
   * When Go is installed, run `go install -v github.com/projectdiscovery/nuclei/v2/cmd/nuclei@latest`
* [SSH-audit](https://github.com/jtesta/ssh-audit)
   * The installation of SSH-audit can be done using `sudo apt install ssh-audit`
* [TestSSL](https://testssl.sh/)
   * TestSSL just needs to be downloaded and placed in the home folder.
   * When the home folder is not `/home/ubuntu` the NSE script should be modified, using the correct path.
* [WhatWeb](https://github.com/urbanadventurer/WhatWeb/)
   * The installation of WhatWeb can be done using `sudo apt install whatweb`