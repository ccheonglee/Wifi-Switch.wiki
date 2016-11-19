Welcome to the Wifi-Switch wiki!

# Wifi-Switch
Switch on/off light via wifi. All messaging using MQTT

# Hardware:
ESP8266 as Wifi Switch to switch 3 solid state relays.

One Dip switch:

Switch 1: To Switch board ID. Board ID = (!Switch2 * 2) + (!SW1). Example, SW1 off, SW2 off, board id = 3. SW1 on, SW2 off, board id = 2. Eventually only board id 2 and 3 supported since SW2 is not functional.

Switch 2: Dont use, remain off. Board will not function if it is switched on.

Switch 3: It is IO0 of ESP8266. Programming purpose. Switch on to enter esp8266 programming mode, switch off for run mode.

Switch 4: No use.

Use VTX to convert 240V to regulated 3.3V directly.

# Setup Process:
## ESP8266:
Resouce Page : https://espressif.com/en/products/hardware/esp8266ex/resources

Follow ESP8266 SDK Getting Started Guide to setup compile environment.

Follow instruction for ESP8266_NONOS_SDK.

You may ignore IoTExample in this documents, since we are not using it. Copy esp_mqtt_proj to your ESP8266_NONOS_SDK directory.

So you have ESP8266_NONOS_SDK\esp_mqtt_proj. And proceed to compile.

For WROOM-02.
./gen_misc.sh option is 1,1,2,0,4 and 1,2,2,0,4 to generate user1.bin and user2.bin, for 40Mhz flash. refer to build configuration.png

upon success you will get what you see at success.png

to program WROOM-02, connect serial port, switch on SW3, power up and follow files and memory map as in program esp8266.png.

Now you should be able to compile the program, and load it into WROOM-02

**Things to modify:**
in esp_mqtt_proj\include\mqtt_config.h

Define your mqtt broker ip (which is your raspberry pi ip) and port, default is 1883 if nothing change.

Define your home wireless router SSID and password to enable ESP8266 to connect to it.

## Raspberry pi 2:
Update your jave version as in java version.png

Install openhab : http://docs.openhab.org/installation/rasppi.html

Install mosquitto as mqtt broker.

remove original configuration folder in openhab which is in /etc/share/openhab.

replace it with the one provided.

**Several thing need to be changes:**
in openhab.cfg

LOCAL MQTT Transport -> if you wish to change your mqtt broker

NTP Binding -> if you wish to change ntp server

Astro Binding -> must change to your house log and lat to make sure astro info is correct, and thus turn on and off the light during the right time.

## my.openHAB
if you wish to connect to your home via hp outside, refer to https://my.openhab.org/