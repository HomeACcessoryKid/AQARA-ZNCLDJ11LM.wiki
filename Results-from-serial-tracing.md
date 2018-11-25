Trace made using Aqara APP via Aqara hub via Zigbee module on internal serial link

Use code to make more sense of this, and use this to make more sense of code  
The last 4digits (2bytes) are CRC-MODBUS, the first 3 bytes are header 55-fe-fe that opens any valid message.
Even though it looks like MODBUS, it is NOT.

![](https://github.com/HomeACcessoryKid/AQARA-ZNCLDJ11LM/blob/master/images/Aqara-2.png)
![](https://github.com/HomeACcessoryKid/AQARA-ZNCLDJ11LM/blob/master/images/Aqara-3.png)