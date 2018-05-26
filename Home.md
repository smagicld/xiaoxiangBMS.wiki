Welcome to the xiaoxiangBMS wiki!

# Is it possible to change the bluetooth name

Unfortunately the bluetooth name (Xiaoxiang BMS) is stored on the bluetooth module itself (not BMS)!
The 2017 bluetooth modules use the TLSR8266 chip. I could not find any informations how to change it. I even think it will be not possible, because the chip is factory (or with special SDK Kit programmer) pre-programmed to be an transparent Bluetooth-UART module with defined name.

One option that might work is to replace the xiaoxiang bms bluetooth module with another one like HC-06. I'm currently working on it. I was able to change the name (AT command: AT+NAMEmyOwnBMS), but must find a way to re-program service UUID to match these from original xiaoxiang BMS.

I'll post an guide here as soon i have working solution.


# Supported Bluetooth Modules

Currently only the 2017 Bluetooth Module is supported.
It is similar to JDY-10 UART module.
Chip Type: TLSR8266

Service UUID is: "FF00"
![2017 Bluetooth Module back](http://www.deszynski.com/wp/wp-content/uploads/2018/05/IMG_0176.png)
![2017 Bluetooth Module front](http://www.deszynski.com/wp/wp-content/uploads/2018/05/IMG_0177.png)
If you have an older model, please submit the pictures and chip type. I'll try to implement it.

# Get your Bluetooth module information

In order to implement other / older bluetooth modules, I need to know the ServiceUUID of the module.
To get it, please do following:
1. Download the BlueCap app from AppStore: [Link](https://itunes.apple.com/us/app/bluecap/id931219725?mt=8)
2. Get the ServiceUUID (Advertisements -> Service UUIDs)
3. Submit these information to me. An picture of the module would be helpful too
4. I'll  prepare an beta build for you for testing


![BlueCap-Advertisements](http://www.deszynski.com/wp/wp-content/uploads/2018/05/IMG_0178.png)
![BlueCap-Services](http://www.deszynski.com/wp/wp-content/uploads/2018/05/IMG_0179.png)
![BlueCap-ServiceCode](http://www.deszynski.com/wp/wp-content/uploads/2018/05/IMG_0180.png)