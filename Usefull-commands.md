# MQTT

## How to forward received sensors messages to MQTT on Linux ?

Install mosquitto-clients (apt-get install mosquitto-clients)

Edit a file called rtl2mqtt.sh ( gedit rtl2mqtt.sh )

Add the following content replacing mqtt.yourserver.com by your server, adding your password if necessary and adding the real path to your rtl_433 binary.

	while true; do 
 		echo "starting forwarding RTL to mosquitto" 
         	{PathToRTL433}/rtl_433 -Fjson | mosquitto_pub -h mqtt.yourserver.com -p 1883 -t 'your_topic/rtl433' -l
 		sleep 5
 	done

Make this script runnable
	chmod 755 rtl2mqtt.sh
and run it
	./rtl2mqtt.sh


By running the following command, you'll be able to listen to messages coming from mqtt.

`mosquitto_sub -v -h mqtt.yourserver.com -p 1883 -t 'your_topic/rtl433' ` 

You will start to receive messages like

	your_topic/rtl433 {"time" : "2019-02-26 19:43:32", "model" : "Nexus Temperature/Humidity", "id" : 193, "channel" : 1, "battery" : "OK", "temperature_C" : 19.200, "humidity" : 45}
	your_topic/rtl433 {"time" : "2019-02-26 19:43:43", "model" : "HIDEKI TS04 sensor", "rc" : 13, "channel" : 5, "battery" : "OK", "temperature_C" : 7.300, "humidity" : 68, "mic" : "CRC"}`
	your_topic/rtl433 {"time" : "2019-02-26 19:43:44", "model" : "HIDEKI TS04 sensor", "rc" : 13, "channel" : 5, "battery" : "OK", "temperature_C" : 7.300, "humidity" : 68, "mic" : "CRC"}`
