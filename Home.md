# LoRaWAN device integration into ttn
- Each device requires a specific code part to parse the sensor data information out of the whole message.
- This function is called "payload decoder".
- In most cases the manufacturer provides this information.
- Nevertheless we share in this repository experiences and the installation procedure including the payload decoder code for the devices we're working with.

## Device Overview
| Wiki-Page | Location| Sensor(s)| Image|
| --- | --- | --- | --- |
|[[avelon-wisely-carbonsense]]| indoor | Temperature, Humidity, CO<sub>2</sub>, Air pressure | <img src="https://github.com/hslu-ige-laes/lora-devices-ttn/raw/master/wiki-files/avelon-wisely-carbonsense_01.png" width="50" align="center"></img>|

## Create an Account
To register your device you’ll need a "The Things Network" account.
1. Go to [account.thethingsnetwork.org](https://account.thethingsnetwork.org/) and [click create an account](https://account.thethingsnetwork.org/register)
   - You will receive an email to confirm your email address. You have 24 hours to do so.
2. Select [Console](https://console.thethingsnetwork.org/) from the menue on top right
3. From the top right menu, select your name and then Settings. Then change the default Handler if the one currently selected is not where you’ll be deploying most of your devices.

## Device configuration
Choose a sensor of the overview [lora-devices-ttn Wiki](https://github.com/hslu-ige-laes/lora-devices-ttn/wiki)