The server:
The webpage has two fields one that can recieve a message and one that shows the current message.  There is also a message history tab that shows which messages that have been written, it comes with a time stamp.
The PHP activates a C-file that handles all the data created on tyhe webpage. When a new message is created the c-file calls a bash script that pushes via OBEX. This allows the reciever to utilise what ever file format they prefer; text, audio or an other format. Worth noting is that the bash script runs an OBEX command to send the file, command that was used is [ussp-push](http://xmailserver.org/ussp-push.html)

The STM32 card:
The card utilises uart and i2c for serial communication between a HC06 BT-module and a OLED screen simmilar to this [product](https://www.adafruit.com/product/326) from adafruit. The screen handles data on a SDA and SCL IO port and recieves power on a VCC input.