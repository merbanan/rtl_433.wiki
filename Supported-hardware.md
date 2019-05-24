This page is a non-exclusive list of supported hardware and where to buy them.

Don't hesitate to add your own hardware!

# Weather sensors

## HIDEKI TS04 sensor

This module is available on some TE923 / IROX USB Pro weather stations

	{"time" : "2019-02-26 19:56:18", "model" : "HIDEKI TS04 sensor", "rc" : 2, "channel" : 4, "battery" : "OK", "temperature_C" : 10.800, "humidity" : 60, "mic" : "CRC"}

It can be configured on 5 different channels.

## Nexus Temperature/Humidity

This very cheap module (5$) is branded as "Digoo". You can probably find it with other names.

	{"time" : "2019-02-26 19:56:25", "model" : "Nexus Temperature/Humidity", "id" : 182, "channel" : 2, "battery" : "OK", "temperature_C" : 19.000, "humidity" : 49}

https://www.aliexpress.com/item/Digoo-DG-R8B-433MHz-Wireless-Outdoor-Digital-Hygrometer-Thermometer-Weather-Station-Sensor-for-DG-TH3330/32862965011.html

It can be configured on 3 different channels, but has an "id".

## Prologue Temperature/Humidity

Found under several different brands such as Avidsen (http://www.bazarcanarias.es/6622-7607-large/estacion-meteorologica-avidsen-617225.jpg) or Daniu (https://www.aliexpress.com/item/32854982956.html?spm=a2g0s.9042311.0.0.4a254c4dftWI8F).

Just keep in mind that according to the comment from 23 Apr 2018 10:07 at https://www.aliexpress.com/i/32856115978.html, some sensors with the same case as the models above can contain in fact a Nexus sensor, so check with the seller, if you don't stick to the aliexpress link at the first paragraph.

Some models do not include humidity sensor, and in that case the reading seems to be always 27.

With humidity sensor:

	{"time" : "2019-05-24 00:20:54", "model" : "Prologue sensor", "id" : 5, "rid" : 149, "channel" : 3, "battery" : "OK", "button" : 0, "temperature_C" : 25.400, "humidity" : 34}

Without it:

	{"time" : "2019-05-24 00:20:42", "model" : "Prologue sensor", "id" : 5, "rid" : 226, "channel" : 2, "battery" : "OK", "button" : 0, "temperature_C" : 23.800, "humidity" : 27}

# Digoo DG-HOSA

Cheap 433Hz button

https://www.aliexpress.com/item/DIGOO-DG-HOSA-Wireless-Remote-DoorBell-Button-For-433MHz-Home-Security-Alarm-Systems/32819858949.html?spm=a2g0s.9042311.0.0.51414c4dBgE8AI

You will receive a few time this message

	{"time" : "2019-04-26 11:37:25", "model" : "Akhan 100F14 remote keyless entry", "id" : 699358, "data" : "0x1 (Lock)"}

You receive sometime this message at the end

	{"time" : "2019-04-26 11:37:25", "model" : "Smoke detector GS 558", "id" : 15850, "unit" : 21, "learn" : 0, "code" : "87bd55"}

