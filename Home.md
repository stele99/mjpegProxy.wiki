# Motion JPEG Python Webcam proxy Server with Authentication
## Overview
Here you can find a small and leightweight python (2) webserver which can retrieve images (snapshots) from various ip cameras or webcams and build a motion jpeg stream on it.
It runs on a raspberry or can be run as well on another device supporting python.

## Sample Installation for a Raspberry
1. put all files in a directory. e.g. /home/pi/mjpegsrv/
2. make the python script executable: chmod u+x /home/pi/mjpegsrv/mjpegserver.py
3. do your configuration in the script: nano /home/pi/mjpegsrv/mjpegserver.py
4. run the script: /home/pi/mjpegsrv/mjpegserver.py &
5. optional: run at startup with adjusting the cront-tab
   crontab -e
   add: @reboot /home/pi/mjpegsrv/mjpegserver.py 

You can access the server: http://<yourIP>:8085/

## Security
As this is based on the simple webserver functionality of Python, i would at least recommend to do the following (if you consider to connect this to the public internet):
1. activate authentication
2. use NGINX as a reverse proxy with SSL Encryption
3. do not run unter root / admin users (not pi)
4. do only grant limited rights to the user you start the script.



That's it.
