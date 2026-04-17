# IoT Lab: Socket to MQTT Pipeline

## Architecture

Sensor → Socket → Edge → MQTT → Cloud

## Setup

- Used localhost (127.0.0.1)
- Port: 5000
- MQTT Broker: broker.emqx.io
- Topic: savonia/iot/temperature

## Files

- socket_sensor.py
- edge_device.py
- mqtt_subscriber.py

## Output

System successfully sends temperature data from sensor to cloud.

## Screenshots

<img width="960" height="540" alt="Screenshot_1" src="https://github.com/user-attachments/assets/7274d7be-80ef-404b-9eea-4fd1ba7b2f6f" />
<img width="960" height="540" alt="Screenshot_2" src="https://github.com/user-attachments/assets/0fdadcac-e882-4fac-9b1e-8c2c04e09fe3" />
<img width="926" height="540" alt="Screenshot_53" src="https://github.com/user-attachments/assets/3d4b722c-169b-456b-9987-753aef19e738" />



