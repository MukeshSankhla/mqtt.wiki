## MQTT Repository
This repository contains a Python application that connects to a Mosquitto MQTT broker, listens for messages on the /events topic, and prints the received sensor values.

### Prerequisites
* Docker installed on your system
* Mosquitto MQTT broker running in a Docker container

### Installation:
* Clone the repository from 'https://github.com/MukeshSankhla/mqtt.git'
* Extract the zip file and open a terminal
* Build the Docker composition using the command 'docker-compose build'
* Run the Docker containers in detached mode with the command 'docker-compose up -d'
![](https://github.com/MukeshSankhla/mqtt/blob/main/images/Screenshot%202024-08-06%20201629.png)
![](https://github.com/MukeshSankhla/mqtt/blob/main/images/Screenshot%202024-08-06%20201652.png)
![](https://github.com/MukeshSankhla/mqtt/blob/main/images/Screenshot%202024-08-06%20202810.png)

### Usage:
* Open the Docker Mosquitto terminal by using windows comand prompt 'docker exec -it mqtt-main-mosquitto-1 sh'.
* Manually publish a message using the command: 'mosquitto_pub -h localhost -t "/events" -m '{"sensor_value":20.2}''.
* Open the mqtt_reader log to receive the values.
![](https://github.com/MukeshSankhla/mqtt/blob/main/images/Screenshot%202024-08-06%20202748.png)

### Code Explanation:
* The mqtt_reader.py script uses the gmqtt library to connect to the Mosquitto MQTT broker and listen for messages on the /events topic. The on_message function is called when a message is received, and it prints the sensor value to the console.
* The docker-compose.yml file defines the services for the Mosquitto MQTT broker and the mqtt_reader application. The Dockerfile defines the build process for the mqtt_reader image.

`import asyncio
from gmqtt import Client as MQTTClient
import logging
import json

logging.basicConfig(level=logging.INFO)`
* 'logging.basicConfig(level=logging.INFO)': Sets up logging to output informational messages.
* on_connect: Callback function triggered when the client connects to the broker. It logs the connection and subscribes to the /events topic with a Quality of Service (QoS) level of 0.
* on_message: Callback function triggered when a message is received. It decodes the payload, parses the JSON data, logs, and prints the sensor_value.