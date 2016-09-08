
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



Clock
* sudo apt-get install ntp - service to keep in sync
* sudo ntpdate -u time.nist.gov - to get the difference in time