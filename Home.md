Welcome to the xiaoxiangBMS wiki!

# Pin protection

The problem is, that the SmartBMS (Xiaoxiang, jiabaida, JBD-SP15S0001, james@lithiumbatterypcb.com or however they are called) does not support PIN protection (at least the boards I was rev-engineering)! They have just an simple interface to exchange data.

The protection layer (PIN) was supposed to be done on the Bluetooth dongle / module.

Now it comes: Before 2018/2017 the BMS was shipped with Bluetooth Dongles which could be programmed. It was possible to change the broadcast name (for example to: myBattery1 instead of Xiaoxiang BMS) and set the PIN!
But now – to save costs –factory pre-programmed Bluetooth Modules without EEPROM memory are delivered. So, no changes can be done like setting custom name or setting PIN on this Bluetooth dongle!

In my opinion, the only way to fully protect your BMS is to replace the Bluetooth Dongle with another one which can be configured (there are plenty on Aliexpress) like HC-06. But then again, if you get such one, you have to know how to use AT commands over Terminal (like AT+NAMEmyOwnBMS) and set other things like Service UUIDs (if you have the wrong one, the BMS will be not recognized by the Apps).
So not everyone can do this on his own.
Maybe if I get enough donations (Paypal: Lukas at Deszynski dot com) I will buy some hardware for testing and write a step-by-step guide how to do this + small software to automate the configuration.

For iOS Apps I will include in next release (v1.1.1) a semi-pin protection.
I will use for this purpose the BMS Name to store the PIN. When the name is like PIN:xxxxxx – then the iOS user will be asked to enter the PIN in order to manipulate the BMS.
NOTE: this will work only for iOS App. You will be still able to access the BMS from an Android device until you replace the Bluetooth dongle.

But if you have another Idea or know maybe undocumented command from the BMS to set the password – let me know.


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