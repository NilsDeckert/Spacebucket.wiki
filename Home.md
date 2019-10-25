## Welcome to the wiki for my Spacebucket!

### Table of contents:

1. [Machine to Machine (M2M) communication](https://github.com/NilsDeckert/Spacebucket/wiki/Machine-to-Machine-(M2M)-communication)

2. [Saving Data using MySQL](https://github.com/NilsDeckert/Spacebucket/wiki/MySQL)

***

Below you can see a few concept pictures and a short text explaining the idea for my fully automated spacebucket, a greenhouse in a very cramped growspace.

The current idea is, that a camera, temperature and humidity sensors (both soil and air) are connected to the [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/). The data is then beeing pushed to the Raspberry Pi 2 where it gets saved (for visualization). Furthermore, the [Raspi 2](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) controls various devices to influence temperature and humdity as well as water the plant inside the greenhouse. Those devices are controlled through a [Gertboard](https://de.farnell.com/gertboard/gertboard/gertboard-komplett-best-ckt-f/dp/2250034), since the Raspi can't handle that high voltages.

![Imgur](https://i.imgur.com/WdDbJ79.jpg)

![Imgur](https://i.imgur.com/yBW460L.png)

![Imgur](https://i.imgur.com/yGtdX3k.png)

*(The caption under the wifi signal says "temperature, air humidity, soil humidity, pictures")*

