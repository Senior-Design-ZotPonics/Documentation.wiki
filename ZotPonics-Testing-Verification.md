# ZotPonics Testing Verification

This document is used to test a completed ZotPonics System. The following sections to test include (1) **API**, (2) **Sensor and Actuator Activation**, (3) **System**, (4) **Electrical**


## API Testing

**Testing POST**

To test all the API's **POST** functionalities, run the following code: `pythonanywhereTest.py`

This script simply tests each POST API function. This includes:
- /add-sensor-data
- /add-lastwatered-data
- /usercontrolgrowth
- /userdemo

If it is not working make sure you have set-up your pythonanywhere configurations properly. You can refer to this wiki here:[ZotPonics API Documentation](https://github.com/Senior-Design-ZotPonics/ZotPonicsRaspPi/wiki/ZotPonics-API-Documentation)

**Testing GET**

To test all the API's **GET** functionalities, test each GET API function by accessing each of the following URLs on a web browser:
- *YOUR_URL*/recentsensordata
- *YOUR_URL*/add-lastwatered-data
- *YOUR_URL*/usercontrolgrowth
- *YOUR_URL*/userdemo

You should be able to see the raw JSON data retrieved from the API.

## Sensors and Actuator Activation 
To test the sensor and actuator activation, please refer to the following: [Sensor & Actuator Testing](https://github.com/Senior-Design-ZotPonics/ZotPonicsRaspPi/wiki/Sensor-Testing)

## System Testing


## You're Done!
:tada::fireworks: