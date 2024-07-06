Welcome to the cabinpi wiki!

# Primary Objectives
* Provide remote monitoring of power and environmental systems
* Provide a mechanism to initiate fire control remotely
* Entertainment

## Systems Monitoring
Previous versions of the cabinpi have focused on using i2c and 1-wire protocol circuits to monitor the environment and an integrated serial port for monitoring the solar controller. This has required custom circuits and cases. This version will focus on using standard ports and COTS components for sensors.  

* Solar Controller: USB RS-232 serial interface to Midnite Classic
* Inverter: USB RS-485 serial interface to Magnum Inverter
* Weather: USB or TCP/IP to unknown weather station. 
* Fire control: USB Z-Wave 800 controller to turn on well and fire pump
* Camera: Undetermined device(s) allowing viewing in all directions to assist in determining when to deploy fire control 

## Software Components
The Cabinpi system consists of multiple software components running on different systems to allow using the system from multiple locations. 
* Sensor logging
* Sensor snapshot storage
* Local control
* Remote monitoring and control 

### Sensor logging
At a configured interval data from each of the sensor platforms needs to be collected into a snapshot. An initial approach is to develop an application or script for each platform using the most appropriate language available, and each script would output the sensor data in JSON format. A master script runs via cron job, consolidates the snapshots and stores them in the snapshot database. 