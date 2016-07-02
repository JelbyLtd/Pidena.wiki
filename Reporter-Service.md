## The Device Reporter Service

In order to report back the device's current status to the master, there is a script running in the background which - at minimum - sends back information about the device's current state (CPU temperature, SD card usage, Model Version, etc). If there are any environment sensors attached to the device, the reporter will also handle the interrogation and processing of the sensor(s).

The script is written in PHP and is essentially a collection of bash commands which are executed by the `shell_exec` function and then processed before storing the MySQL database _but only if different to the most currently stored value_.

The script is a constant loop but includes a sleep function to prevent reporting back too frequently. By default, this is 2 seconds but can be set for each individual device.