#Welcome to the SSH_connect wiki!
Just a simple wiki to lay out ideas for things to add/change in the ssh_connect.sh script. 

##Random (out of order) things to add to the script:
* check if root, recommend to not be root
* check if script is started automatically by new bash prompt, prompt to add if it's not
* add option to run from every new bash shell or only from SSH connected bash shell
* check if SSH is installed, prompt to install if it's not
* change mainMenu function to utilize variables after the whiptail menu instead of a fixed list of options
* add advanced menu selection to mainMenu.  Advanced menu will have options that can be toggled
* create a first run function that does a few checks and prompts to setup script.  Can be re-run from advanced menu
* auto prompt to add SSH key to destination server if enabled
* add ability to specify a custom port to connect via SSH
* Add logging.  Specifically to log timestamps for connections made.  Also error logging.