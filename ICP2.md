This ICP is about using the Temperature and humidity Sensor with the dust sensor to get data that could represent what a weather stations data they get. 

In the ICP2 Folder there is code for the sensors to work by themselves but there is also another one for that they can work together. 

https://youtu.be/bk5oqQCXtT0 

The Youtube link shows the Sensors working together to get data and posting it to a Serial monitor where we can see what they are reading. 

Now to note. I was unable to get the Wifi Sensor to work. It seemed as if I could not get the Arduino to communicate with it properly. I tried doing the simple "AT" command to see if it would at least say "OK" back as a reply but I was unable to ever get a "OK" back. 

I followed https://create.arduino.cc/projecthub/PatelDarshil/how-to-communicate-with-esp8266-via-arduino-uno-f6e92f?ref=tag&ref_id=esp8266&offset=6 for a tutorial to get it to work but still I could not get a reply of "OK" to confirm that the Arduino would communicate with it. I only got a reply of ERROR in the serial Monitor.