I’d like to discuss some of the code I used in the program, just to have a more clear idea of how the code works.

Declaration of the RTS and NFC variables which implement the methods each of them needs to gather information from devices
`
TC_DS1307 RTC;
Adafruit_PN532 nfc(IRQ, RESET);
`
In the setup function, we run the code we want to be executed once, usually for initializing variables and instances. As we can see we have serial.begin() which starts the serial connection at 19200 baudrate and the nfc.begin() starting the nfc connection.
By default, the PN532 waits forever to a tag to enter its field, so we need to specify a timeout (0x0A HEX) purely by programmer choice.
Then the three leds are initialized as output via the pinMode method.
The other methods are some default configuration methods that the PN532 needs for running.

    ` void setup(void) {

	Wire.begin();                        
	Serial.begin(19200);
	nfc.begin();                        
	nfc.setPassiveActivationRetries(0x0A);
	int pin = 13;
	pinMode(pin, INPUT);         
	digitalWrite(pin, HIGH);    
	pinMode(giallo, OUTPUT);
	pinMode(verde, OUTPUT);
	pinMode(rosso, OUTPUT);
        uint32_t versiondata = nfc.getFirmwareVersion();

	nfc.SAMConfig();
	//setDateTime();
        }
`
This is the snippet that creates the buffer which will be sent via serial to the listening 
C# application.
As we can see we put together lots of information, such as time,date,gate id, and tag id.
All of this is wrapped on an if-clause checking if the id we just received is the same as the old one, preventing this code from execution in case that is true.
We have a global String variable “memoria” with the tag id, refreshed each time.

                     `  data_ = (String)now.year();
			data_ += "/";
			app = (String)now.month();
			data_ += app;
			data_ += "/";
			app = (String)now.day();
			data_ += app;
			data_ += " ";
			app = (String)now.hour();
			data_ += app;
			data_ += ":";
			app = (String)now.minute();
			data_ += app;
			data_ += ":";
			app = (String)now.second();
			data_ += app;

			package += ";";
			package += id_gate;
			package += ";";
			package += data_;
			package += "!";
			package.toCharArray(invio, 50);



The buffer is finally ready for being sent, so we send it via serial as a char array
`for (int i = 0; i < package.length(); i++)         //trasmetto il pacchetto con il seriale
{
				Serial.write(invio[i]);
}
digitalWrite(giallo, HIGH);
`
Last but not least, the function listen(). The listen function is called repeatedly to listen for incoming messages from the C# application (A grant or a deny code). It does nothing but turn on the green or the red led and turn off the yellow one. 
`    void listen()
    {
           if (Serial.available()>0)
    	    {
		    incomingByte = Serial.read();
		    if (incomingByte == 1) {
			    digitalWrite(giallo, LOW);
			    digitalWrite(verde, HIGH);
			    delay(1000);
			    digitalWrite(verde, LOW);
		    }
		    if (incomingByte == 2) {
			    digitalWrite(giallo, LOW);
			    digitalWrite(rosso, HIGH);
			    delay(1000);
			    digitalWrite(rosso, LOW);

		    }

	    }
    }`
