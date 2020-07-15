# LoRaWAN device integration into ttn
- Each device requires a specific code part to parse the sensor data information out of the whole message.
- This function is called "payload decoder".
- In most cases the manufacturer provides this information.
- Nevertheless we share in this repository experiences and the installation procedure including the payload decoder code for the devices we're working with.

## Device Overview

| Wiki-Page | Location| Sensor(s)| Image|
| --- | --- | --- | --- |
|[[avelon-wisely-carbonsense]]| indoor | Temperature, Humidity, CO<sub>2</sub>, Air pressure | <img src="https://github.com/hslu-ige-laes/lora-devices-ttn/raw/master/wiki-files/avelon-wisely-carbonsense_01.png" width="50" align="center"></img>|
|[[dragino-lht65]]| indoor with outdoor sensor | Temperature, internal as well Humidity | <img src="https://github.com/hslu-ige-laes/lora-devices-ttn/raw/master/wiki-files/dragino-lht65_01.png" width="50" align="center"></img>|
|[[nke-watteco-flash-o]]| indoor | LED Flash impulse counter | <img src="https://github.com/hslu-ige-laes/lora-devices-ttn/raw/master/wiki-files/nke-watteco-flash-o_01.png" width="50" align="center"></img>|