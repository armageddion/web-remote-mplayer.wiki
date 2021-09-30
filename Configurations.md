# Config

Most configurations are set through environment variables. Configs in `conf/config.py` can be used if env vars arent being used. 
Since I couldn't be bothered to use a production server for such small install, you must use `FLASK_APP` env var in order to use flask. Alternatively, you can use main.py to run it... 

Additional configs that might be helpful that aren't found in the README:
- give user running this app reboot privilege by adding the following line to /etc/sudoers.d/reboot_privilege: 

   `<user> ALL=(root) NOPASSWD: /sbin/reboot`
- set `<user>` to autologin and add the following to ~/.bashrc:

   `sh /home/zindor/zindor_start.sh`

## logging
Logging setup is done in /app/__init__.py where you can define your own paths and deets. By default logs will go to logs folder, roll over when size = 10kB and 5 most recent will be kept. 