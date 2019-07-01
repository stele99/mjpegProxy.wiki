# Motion JPEG Python Webcam proxy Server with Authentication
## Overview
Here you can find a small and leightweight python (2) webserver which can retrieve images (snapshots) from various ip cameras or webcams and build a motion jpeg stream on it.
It runs on a raspberry or can be run as well on another device supporting python.

## Sample Installation for a Raspberry
1. put all files in a directory. e.g. /home/pi/mjpegsrv/
2. make the python script executable: chmod u+x /home/pi/mjpegsrv/mjpegserver.py
3. do your configuration in the script: nano /home/pi/mjpegsrv/mjpegserver.py
4. run the script: /home/pi/mjpegsrv/mjpegserver.py &

You can access the server: http://<yourIP>:8085/

That's it.
