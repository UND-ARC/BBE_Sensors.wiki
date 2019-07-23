* MPU6050 datasheet can be found here: https://github.com/UND-ARC/research/blob/master/docs/Avionics/datasheets/imu-mpu6050.pdf

The MPU6050 "interface" files can be found in the following folder on the BeagleBone Enhanced:
`/sys/bus/iio/devices/iio:device<X>`, where `<X>` is either `0` or `1`.  It must be detected dynamically as the device addresses can change.  Once the appropriate folder has been located, the interface files are as listed:

```
drwxr-xr-x 6 root root    0 Jul 20 00:14 .
drwxr-xr-x 5 root root    0 Jul 20 21:25 ..
drwxr-xr-x 2 root root    0 Jul 22 23:29 buffer
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 current_timestamp_clock
-r--r--r-- 1 root root 4.0K Jul 22 23:29 dev
-r--r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_matrix
-r--r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_mount_matrix
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_scale
-r--r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_scale_available
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_x_calibbias
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_x_raw
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_y_calibbias
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_y_raw
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_z_calibbias
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_accel_z_raw
-r--r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_mount_matrix
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_scale
-r--r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_scale_available
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_x_calibbias
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_x_raw
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_y_calibbias
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_y_raw
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_z_calibbias
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_anglvel_z_raw
-r--r--r-- 1 root root 4.0K Jul 22 23:29 in_gyro_matrix
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_temp_offset
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_temp_raw
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 in_temp_scale
-r--r--r-- 1 root root 4.0K Jul 20 15:10 name
lrwxrwxrwx 1 root root    0 Jul 22 23:29 of_node -> ../../../../../../../firmware/devicetree/base/ocp/i2c@44e0b000/mpu6050@68
drwxr-xr-x 2 root root    0 Jul 22 23:29 power
-rw-r--r-- 1 root root 4.0K Jul 22 23:29 sampling_frequency
-r--r--r-- 1 root root 4.0K Jul 22 23:29 sampling_frequency_available
drwxr-xr-x 2 root root    0 Jul 22 23:29 scan_elements
lrwxrwxrwx 1 root root    0 Jul 22 23:29 subsystem -> ../../../../../../../bus/iio
drwxr-xr-x 2 root root    0 Jul 22 23:29 trigger
-rw-r--r-- 1 root root 4.0K Jul 20 00:14 uevent
```

In order to positively identify the device before attempting to utilize the information, the contents of the read-only `name` file must be `mpu6050`.  From this point, some math must be done to obtain gyroscopic information:

acceleration\<axis\>[units: g] = `in_accel_<axis>_raw`[unitless] * `in_accel_scale`[unitless]  
angle\<axis\>[units: rad] = `in_anglvel_<axis>_raw`[unitless] * `in_anglvel_scale`[unitless]  
