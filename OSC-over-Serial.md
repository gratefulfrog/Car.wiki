# Remote Control: Android->OSC-SLIP->Bluetooth->OSC->Arduino
  * [Android code](https://github.com/gratefulfrog/Car/tree/master/Arduino/CarMAControlerAndroid)
  * [Arduino code](https://github.com/gratefulfrog/Car/tree/master/Arduino/CarMA)


# Processing on [Linux over USB](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/OSCExperimants/SimpleOSCWriteToSerial) OSC Messaging over Serial

OSC over Serial uses the [Serial Line Prototocol](https://en.m.wikipedia.org/wiki/Serial_Line_Internet_Protocol).

Processing sends an OSC message.
* device = new Serial(this, portName, 115200);
* Message object is created
* field values are added
* sendSLIP(Message.getBytes()) // formats and sends over Serial device
  The code for sendSLIP is worth looking at:
```
final int END = 0300;
final int ESC = 0333;
final int ESC_END = 0334;
final int ESC_ESC = 0335; 

int nbBytes2Send(byte[] packet) { 
  int res = 2;
  for (int i=0; i<packet.length; i++) {
    switch (packet[i]) {
      case (byte)END:
      case (byte)ESC:
        res+=2;
        break;
      default:
        res++;
        break;
    }
  }
  return res;
}

// magical SLIP to Serial converter!
void sendSLIP(byte[] packet) { 
  //device.write(END);
  byte outgoing[] = new byte[nbBytes2Send(packet)];
  int oInd =0;
  outgoing[oInd++]=(byte)END;
  for (int i=0; i<packet.length; i++) {
    switch (packet[i]) {
      case (byte)END:
        outgoing[oInd++] = (byte)ESC;
        outgoing[oInd++] = (byte)ESC_END;
        break;
      case (byte)ESC:
        outgoing[oInd++] = (byte)ESC;
        outgoing[oInd++] = (byte)ESC_ESC;
        break;
      default:
        outgoing[oInd++] = packet[i];
        break;
    }
  }
  outgoing[oInd++]=(byte)END;
  bt.broadcast(outgoing);
}
```

# Processing on [Android over bluetooth](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/OSCExperimants/AndroidOSCWriteBluetooth)
Using this same function, in simple way, I was able to send OSC from Android via bluetooth to the same arduino code, simply replacing the USB serial connection by the BT module.

# [Arduino code](https://github.com/gratefulfrog/Car/tree/master/Arduino/Tests_and_Old/OSCExperimants/ReceiveOSCSerial) to receives OSC and acts on its contents.
* SLIPEncodedSerial SLIPSerial(Serial);
* SLIPSerial.begin(115200);
* message is read and dispatched to a function that will read the fields and act
```
void loop(){ 
  msgMgr->stepLoop();
  heartBeat();
}

// and then the code for stepLoop()
MsgMgr::stepLoop(){
  if (SLIPSerial->available() > 0){
    OSCMessage msgIN;
    int size;
    while(!SLIPSerial->endofPacket()){
      if( (size =SLIPSerial->available()) > 0){
          while(size--)
            msgIN.fill(SLIPSerial->read());
      }
    }
    
    if(!msgIN.hasError()){
      msgIN.dispatch("/led", LEDcontrol);
    }
  }
}

```