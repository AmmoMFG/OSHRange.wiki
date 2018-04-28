OSHRange - Open Source Hardware Range and Scoring system

This is built mostly on a previous project called "OpenRange" however someone has now trade-marked that as another product. This project uses the OSH name as all of the hardware and software that makes it operate is 100% open source and will be made freely available from the GitHub or other sources.

## Hardware

There are three hardware components:

* Target sensor - Monitors the target for hits
* Shot Timer - Controls the start buzzer, counts shots fired.
* Central Control - A box that receives data from sensors and timers writes them to a database and formats it for web presentation

## Software

The software consists of three components as well, one for each hardware component. However the Central Control software rather than being written in C/C++ for the arduino will be written in a number of languages and depend very heavily on the operating system of the RasPi SoC.

# Component Requirements

This is an overview of the requirements of each component. 

## Target sensor

The target sensor will be a box that will sit either on, or near the target, it will have a sensor (at the moment a microphone held to a steel target, with either glue or a magnet. Or to a plastic target using either glue or a clip. This sensor will measure "hits" on the target.

The sensor box will have a battery, and use either a radio or wired link to connect back to the Central Control. Obviously, there is a need for the target sensors to be multiplexed and addressed individually. The wired link will provide both power and control of the target sensor.

## Shot Timer

The shot timer is another client sensor that will consist of:

* Timer 
* Buzzer
* Start button
* Microphone

The start button will be pushed, and then at a random delay the buzzer will go off from 2-5 seconds after button release, the software will then detect shots fired and will note the time since start of each shot. It will send this data to the Central Control which will put all of this information into a table. The Central Control will also measure the hits, and knowing how many shots fired calculate an hit average, in addition to a: Total Time and Split Time.

## Central Control 

Central Control (in general terms) is a computer that will take Input from the sensors, perform all of the calculations, and then tabulate all of the data and present it on a web-page. The plan at the moment is to make it run on a RasPi Zero, or derivative platform, however since the RasPi runs a linux based operating system, it is likely the central control system could run on other linux based systems as well. 