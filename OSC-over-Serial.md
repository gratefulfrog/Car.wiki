OSC Messaging over Serial

Processing sends and OSC message.
* device = new Serial(this, portName, 115200);
* Message object is created
* field values are added
* sendSLIP(Message.getBytes()) // formats and sends over Serial device

Arduino receives it and acts on it.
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