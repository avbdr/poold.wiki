Application were tested with Tristar Pump but seems it should be working with Ecostart pumps too since their protocol is the same.
**NOTE: ** After power on, pump wont be replying for the commands for 1 minute, after that pump will be working properly.
 
1. In order to remotely control the pump pump control unit should be disconnected. Unfortunately you wont be able to control the pump over rs485 and with display on at the same time.

2. Connect A and B ports on the pump to A and B ports to your RS485 adapter 

![image](https://user-images.githubusercontent.com/3286514/176779922-c8f318cd-c838-44cf-bd94-4d21fb6312f1.png)

3. On VSP models there are 5 dip switches which can be used to set different pump addresses. Some pumps doesnt have DIP switches. In this case pump address will be 0. Here are addresses which are known.
    a. DIP 1,2,3,4,5 OFF -- address 0
    b. DIP 1,3,4,5 OFF DIP 2 ON -- address 1
 
4. In the config.js configure your pump as:
```
    "units": {
...
        "poolPumpNew" : {
                "type": "haywardvsp",
                "address": 0,
                "debug": "network"
        },
...
   }
```
If you want to dump network traffic use debug: network. Otherwise this parameter can be skipped.

To control the pump from home assistant use the following configuration:


