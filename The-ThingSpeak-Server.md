# Sending Results to the Cloud
## Introduction
[ThingSpeak](https://thingspeak.com/) is a cloud based service that allows you to collect and analyse data streams from Internet connected sensors. It is provided by (c) MathWorks, the company behind MatLab. A MathWorks account must be registered before being able to use the services. Free accounts are available but have certain limitations.
## Channels
In order to create a dash board with widgets that show the results from your sensor you must create a ThingSpeak channel. With a free account you may have up to four channels maximum.
 
![my ThingSpeak channels](images/my_channels.png)

Each channel can have a maximum of eight fields, which corresponds to eight sensor values. 

![ThingSpeak Channels](images/ts_channels.png)

For each field that you enable, a chart will be created. These charts display the values that have been received by ThingSpeak for the corresponding field.
A limited number of widget is available showing the current state of the sensor.

![ThingSpeak Widgets](images/widgets.png)

For the IoT4AQ demo I have created a gauge for temperature and humidity in addition to the charts for
* temperature
* humidity
* pm 1.0, pm 2.5, pm 10 dust concentration measurements
