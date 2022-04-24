# About the project

This project seeks to automate the process of 1) listening to bluetooth thermometers / hygrometers, and 2) switching smart plugs off an on; particularly when those smart plugs are controlling infrared panel heaters or other inexpensive, safe, electrical heating devices.

# Architecture

![architecture diagram](https://drive.google.com/uc?id=1Ou8uG74sjDqD0kGYJg5DkD5vumICnveZ)


[Architecture diagram link](https://docs.google.com/drawings/d/1zKq6OufqpD5Jf-5vY8Ynvn4B3upaHokV5EIA2D_sQYk/edit?usp=sharing)

## `thermo` service

*`thermo.py`*

The `thermo` service is the main thermostat loop. It loads its configuration, then begins listening for bluetooth advertisements from a `sensor`.

### `sensor`

A `sensor` is a thermometer device that has been placed in an area (called a zone) that you would like to heat.

`thermo` assumes you are using a bluetooth low energy (BLE) thermometer, basically because the author is lazy and doesn't want to be replacing AAA batteries all the time.  At this time, the project supports [Govee Bluetooth Thermo-Hygrometers](https://ca.govee.com/collections/thermo-hydrometer/products/govee-bluetooth-thermo-hygrometer) model 5075, though in theory any reasonable ble emitting thermometer would do.  

### `zone`

A `zone` is an area of a building (often a room) that you want to control the temperature of. This application works by setting up separate zones, each with its own heater, sensor and smartplug.

### `panel`

`thermo` assumes the use of electric infrared panel heaters, such as the [Wexstar](https://www.wexstar.com/infrared-heaters) 600 watt. Any infrared heating panel, or safe source of electric heat, will do. Please do not use any heating device unsafely. The infrared panels being used by most users today are very good at warming up a *room*, say a 14x14 room with a door. They aren't quite as good at heating larger open plan areas of a home.

### `smartplug`

`thermo` assumes that all panels are plugged in to smart plugs. This project currently supports the Kasa wifi protocol, though, again in theory any wifi (or IP) addressable smartplug that can be controlled with Python should work fine.

## Zone Manager

The Zone Manager is a small http service that provides the thermostat UI. It relies on services to read and write configuration, and also read and write current conditions. 


## Hardware and Operating System
Thermo assumes it is being installed on a Raspberry Pi.
* README instructions focus on Raspbian 
* Everything assumes an updated version of the stock python3 that ships with Raspbian
* No effort to debug on other bluetooth chips is being made



# About the author

## Climate focused
I've recently become very interested in the kinds of societal and engineering solutions that we must put in place in order to manage the thin layer of breathable gas that surrounds the rock we live on, which eventually led me to making this project.

## Software professional
I work for VNDLY, a Workday company, in a software leadership role. Before that I worked as a consultant for [ThoughtWorks](https://www.thoughtworks.com/). I've written lots of PHP and [.NET](https://www.kylehodgson.com), a decent amount of Java, Python and JavaScript. In a former life I was a UNIX and Linux sysadmin.

## Raspberry Pi enthusiast
My first foray in to Raspberry Pi was to set up an [ADSB receiver](https://flightaware.com/adsb/stats/site/149019). This project is now my second.

## EV enthusiast
My wife and I bought a Kia Soul EV back in 2018, and have added an IONIQ5 to the drive way recently. For a bit, my obsession with the IONIQ5 and quest to figure out how to get two chargers working in one home with a modest panel led me to create [EV, Eh?](https://www.youtube.com/channel/UCokNaUG1pjHcYoKfL-QHdPw), my YouTube channel.
