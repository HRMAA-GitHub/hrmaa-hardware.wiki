# HRMAA Hardware

Hardware side consists of Android-Bluetooth interface and ECG sensors.
Currently, android-Bluetooth interface application is ready but has a [bug](https://github.com/shashankRanaNoidaWala/HRMAA-Prototype/commit/bab11284d5e57a0bc75cd264aec27ccf36859ba9), while work is going on with data analysis team to make a stop gap program to actually measure heart rate programmatically (currently we are using excel data streamer to do that). After we are done with the ecg program, we can integrate it with interface app (or HRMAA app).

## ECG

### Connections

We are using AD8232, standard ECG wires and single use electrodes for measuring heart rate. HC-05 Bluetooth Classic module would be used for Bluetooth interface. The below given connections works for both android interfacing application and for ECG heart rate measuring code (both are not integrated yet). For ECG data measurement, remove the HC-05 module.

<img src="https://user-images.githubusercontent.com/101785829/201509615-fcc387d4-5fa1-4963-9029-896195f34ed5.png" width="755" height="400">

### Some remarks about the code

- The LO+ and LO- inputs ensure that all 3 pins are properly connected. If they are high (i.e., the electrodes are loose), this should be notified to the user

### Measurement

Currently we are measuring the data by using <b> Excel's Data Streamer </b> extension, which can be downloaded free of cost. The distance between minima is taken as rr distance, inverse of which give heart rate in beats per sec. The following can be better approaches to do the same, which we would like to explore int the future.
- See difference b/w local heart minimas, min diff b/w heart rest heart rates is 60ms. Herein the value 150 doesn't matter, it is relative
- Use shape of the graph to get heart rate, absolute values don't matter


## Bluetooth-Android Interface

We are using HC-05 module to communicate with the ECG sensor, using Bluetooth classic technology, we might switch to BLE in future. The application code with can be found from the (main repo)[https://github.com/shashankRanaNoidaWala/HRMAA-Prototype/tree/main/app/src/main/java/com/devsoc/hrmaa/bluetooth], was written in Kotlin, a basic knowledge of Kotlin including coroutines and Bluetooth standard library is necessary to comprehend it. 

Currently the Arduino takes data from ECG sensor, sends it to HC-05 as Serial output using println() command, which sends data as a String. We are exploring the ways to send data complete with timestamp and as an int, and to read it from Android accordingly. 

If the application crashes, restart it. It can crash on reconnection.