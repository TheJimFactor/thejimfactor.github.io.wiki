
Misc:
* Update DateTime on system -sudo ntpdate time.nist.gov

SSH:
* eval `ssh-agent -s`
* ssh-add ~/.ssh/id_rsa 

Bash
* redirect output - command-name >  output.txt
* redirect error - command-name 2> errors.txt

Processes:
* find process: ps aux | grep 'firefox'
* kill all process by name: pkill -f firefox

Top
* Sort by CPU with n, press M to sort by Memory usage - [Stack Overflow Top](http://unix.stackexchange.com/questions/128953/how-to-display-top-results-sorted-by-memory-usage-in-real-time)
Ubuntu 14.04 Upstart
* manipulate a service - sudo service apache2 stop/start/restart/status

Clock
* sudo apt-get install ntp - service to keep in sync edit config file with iburst to update time quicker - http://support.ntp.org/bin/view/Support/GettingStarted#Section_3.1.4.
* sudo ntpdate -u time.nist.gov - to get the difference in time