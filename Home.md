<h2>"Communicating through Bluetooth between Raspberry Pi and Arduino"</h2>
<h3>Arduino part</h3>
I connected the Bluetooth module’s rx to 11, tx to 10 and gn to gnd and vcc to 5v. The en pin was also HIGH (applying 3.3V) Then I powered up the arduino and also the Bluetooth module. Then I uploaded this code to Arduino:


I opened the serial monitor And using the "AT" command I set the name and also the Bluetooth module to Master. I used these commands to do so :

"AT+NAME=ER" (for name)
"AT+ROLE=1" (for Master)
Then I bind this module with the other Bluetooth module using its Mac address. The command was:
"AT+BIND= (mac of the Bluetooth connected with arduino)"
Now, whenever both of the modules are on these two modules will automatically pair. 

<h3>Raspberry Pi part</h3>
Firstly, I connected the Pi to my router and an IP was assigned to the Pi using the router's DHCP. Then I figured out the Pi's assigned address using the router's admin panel, and used "Putty" to connect to Pi over ssh using the IP address.
 Then I connect the Bluetooth module's rx to pi's tx pin and Bluetooth module's tx pin to pi's rx pin. 
Since this module is capable of communicating using the serial, so I connected it with the Pi's serial pins. Then I installed "" package in order to communicate with the Bluetooth. And wrote this script in python:



The Bluetooth module was in slave mode.
Then I browse to that directory using the Linux commands and then ran that script.

<a href="http://blog.miguelgrinberg.com/post/a-cheap-bluetooth-serial-port-for-your-raspberry-pi">Reference</a>


<h3>Integration of the both parts</h3>
Now the modules get connected automatically whenever both of them are up. One thing about the HC05 is whenever they are paired the blinking of the led of the Bluetooth module gets slower as in it blinks in every 2sec, and if it is not paired it blinks in every second. And I tried to connect with those individually using my phone's Bluetooth but since they are already paired, both of them refused my Phone's Bluetooth connection prompt.
The I send some data from the serial monitor of the arduino and that data showed up in putty which was connected with the Pi. I did it vise versa and it worked!

