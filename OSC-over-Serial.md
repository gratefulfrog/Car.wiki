# Processing on [Linux over USB](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/OSCExperimants/SimpleOSCWriteToSerial) OSC Messaging over Serial

OSC over Serial uses the [Serial Line Prototocol](https://en.m.wikipedia.org/wiki/Serial_Line_Internet_Protocol).

Processing sends an OSC message.
* device = new Serial(this, portName, 115200);
* Message object is created
* field values are added
* sendSLIP(Message.getBytes()) // formats and sends over Serial device

# Processing on [Android over bluetooth](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/OSCExperimants/AndroidOSCWriteBluetooth)
Using this same function, in a very primitive way, I was able to send OSC from Android via bluetooth to the same arduino code, simply replacing the USB serial connection by the BT module.

# [Arduino code](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/OSCExperimants/ReceiveOSCSerial) to receives OSC and acts on its contents.
* SLIPEncodedSerial SLIPSerial(Serial);
* SLIPSerial.begin(115200);
* message is read and dispatched to a function that will read the fields and act
```
void loop(){ 
  OSCMessage msgIN;
  int size;
  while(!SLIPSerial.endofPacket()){
    if( (size =SLIPSerial.available()) > 0){
        while(size--)
          msgIN.fill(SLIPSerial.read());
    }
  }
  
  if(!msgIN.hasError()){
    msgIN.dispatch("/led", LEDcontrol);
  }
}
```