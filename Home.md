

# Overview <img src="logos/256.png" width="32">

The MARS logger records RGB camera frames at 30Hz and IMU readings at 50+ Hz and 
the two data streams are synced to one clock source.

# Installation
* [iOS](Installation_iOS.md)
* [Android](Installation_Android.md)

# Data Format
* [Format description](Format_Description.md)
* [Sample data](Sample_Data.md)

# Record data
## iOS

Open the Mars Logger app, press the Record button to start logging, and press the Stop button to finish logging.
TODO: will exposure lock at the startup or at the tap? Can it be unlocked with long press?
Tap the screen to lock focus and exposure at a particular area in the camera view. Long press the screen to unlock the focus.
Once finished, the Export button may be pressed to email the video frame metadata and inertial data to a user-specified mailbox.
TODO: confirm the below statement? 
This is optional as you may share the files via AirDrop and connection to maplab.

## Android

Open the Mars Logger app, press the Record button to start logging, and press the Stop button to finish logging.
Tap the screen to adjust ISO and exposure.


# Transfer data
* [iOS to Windows](Transfer_iOS_Windows.md)
* [iOS to Mac](Transfer_iOS_Mac.md)
* [Android to Windows](Transfer_Android_Windows.md)
* [Android to Ubuntu](Transfer_Android_Ubuntu.md)


# Clean data
* [iOS](Clean_iOS.md)
* [Android](Clean_Android.md)

# Convert to Rosbag 
Please use the [bagcreator in python](https://github.com/JzHuai0108/vio_common/blob/master/python/kalibr_bagcreater.py) 
for creating a rosbag from the recorded visual inertial data.

