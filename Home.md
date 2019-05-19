Welcome to the esp-grow wiki!
This project is designed to be a plant monitoring systems using off the shelf components and sensors. 
The project uses a Wemos D1 (ESP-12F) ESP8266 as the main computer, capacitive soil sensors and DHT11/22 for air temperature and humidity and an ultrasonic sensor and pump to water the plant and monitor the water bucket height. The lighting is done with a standard white label amazon smart plug due to convenience.

The unit monitors the soil moisture, air temperature, and humidity then reports the data on a webpage that the esp8266 hosts. When the soil sensor is below a set point it will water the plant, when the water bucket is low it will alert you.

With my current prototype iteration, I am only required to fill the bucket of water and add fertilizer once a week.