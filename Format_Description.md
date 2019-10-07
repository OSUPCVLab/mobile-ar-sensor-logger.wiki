# File types

The camera frames are saved to a H.264/MP4 video. 

The metadata for each frame is saved to a csv file.

For android devices, because the metadata entry may not match exactly frames in the video, timestamps for frames are saved separately into a csv file.

The inertial readings are saved to a csv file.

# Locations

For iOS devices, the video locates in the Photos album which can be viewed by the Photos App. The other data files are in the data directory of the Mars logger app which can be browsed with the Files app (available in iOS 11+).

For Android devices all the data files are in the data directory of the Mars logger app which can be browsed with the Files app.

# Formats

Each line in the metadata csv for the iOS app

```
Timestamp[nanosec], fx[px], fy[px], cx[px], cy[px], exposure duration[nanosec]
```

Each line in the metadata csv for the Android app

```
Timestamp[nanosec],fx[px],fy[px],Frame No.,Exposure time[nanosec],Sensor frame duration[nanosec],Frame readout time[nanosec],ISO,Focal length,Focus distance,AF mode
```

Each line in the frame timestamps csv for the Android app
```
Frame timestamp[nanosec]
```

Each line in the IMU csv
```
Timestamp[nanosec], gx[rad/s], gy[rad/s], gz[rad/s], ax[m/s^2], ay[m/s^2], az[m/s^2]
```

