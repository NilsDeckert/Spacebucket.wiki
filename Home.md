## Welcome to wiki for my Spacebucket!

Below you can see a few concept pictures and a short text explaining the idea for my fully automated spacebucket, a greenhouse in a very cramped growspace.

![Imgur](https://i.imgur.com/yBW460L.png)

![Imgur](https://i.imgur.com/yGtdX3k.png)

*(The caption under the wifi signal says "temperature, air humidity, soil humidity, pictures")*

The current idea is, that a camera, temperature and humidity sensors (both soil and air) are connected to the [Raspberry Pi Zero W](https://www.raspberrypi.org/products/raspberry-pi-zero-w/). The data is then beeing pushed to the Raspberry Pi 2 where it gets saved (for visualization). Furthermore, the [Raspi 2](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) controls various devices to influence temperature and humdity as well as water the plant inside. Those devices are controlled through an [Gertboard](https://de.farnell.com/gertboard/gertboard/gertboard-komplett-best-ckt-f/dp/2250034) since the Raspi can't handle that high voltages.