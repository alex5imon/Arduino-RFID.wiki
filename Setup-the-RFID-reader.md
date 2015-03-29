### Setup the hardware

You will need to connect 6 pins from the reader to the ICSP pins in the Arduino Uno and another pin to Digital pin 9

![Arduino](http://i.imgur.com/Ycuklkf.png)
![RFID](http://i.imgur.com/EfB90n5.png)
![Pins](http://i.imgur.com/Ajf3Ou1.png)

It is better to solder the pins to reader in order to ensure it doesn't lose connectivity. If this happens the reader will need to be reset.  

### Setup the library

1) Download the RFID library from [here](https://github.com/miguelbalboa/rfid/archive/master.zip)  
2) Extract it  
3) Copy it to your Arduino folder and reopen the IDE  
4) Now you should see this:  
![Library](http://i.imgur.com/cJyUmVk.png)

### Load a sketch

* [Print UID](https://github.com/alex5imon/Arduino-RFID/tree/master/print_uid): this sample demonstrate a very simple way of reading the UID of a card. Open `Tools` > `Serial Monitor` to see the output