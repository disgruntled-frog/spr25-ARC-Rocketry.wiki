## Sensors We are Using

- **ACC**: High-G Accelerometer
- **IMU**: 6 DOF Inertial Measurement Unit
- **BARO**: MEMS Barometric Pressure Sensor
- **GPS**: GPS Module

## Functionality of Each Sensor

- **ACC**: Turned on only for the launch due to the high acceleration environment (36g) exceeding the **IMU** maximum G rating of 16g
- **IMU**: Raw data is 3-axis Acceleration data and 3-axis Gyroscopic data. This will be used to determine position, velocity, and attitude.
- **BARO**: Used for determining altitude. This will be used in conjunction with the **IMU** and **GPS**. The IMU is is prone to drift, but samples significantly faster therefore it is vital for processing data for active controls, the **BARO** and **GPS** will serve as anchor points to correct drift and add an additional level of accuracy.
- **GPS**: Gives absolute position but has slow sample rate (1-10Hz) and can be a weak signal. For these reasons we will need to fuse this data with the other sensors to give us the best accuracy and precision.