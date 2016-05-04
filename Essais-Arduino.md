# Code Arduino

## Rotation du moteur dans les deux sens (code à revoir)

`const byte encoder0pinA = 2;//A pin -> the interrupt pin 0`

`const byte encoder0pinB = 3;//B pin -> the digital pin 4`

`const byte enA = 6;`

`const byte I1 = 12;`

`const byte I2 = 11;`

`byte encoder0PinALast;`

`int duration; //the number of the pulses`

`boolean Direction; //the rotation direction `

`byte A, prevA;`

`byte B, prevB;`

`double _PI_ = 3.14159265359;`
 
`void setup()`

`{  `

  `Serial.begin(57600);//Initialize the serial port`

  `EncoderInit();//Initialize the module`

  `Serial.println(PI);`
`}`
 
`void loop()`
`{`
  `digitalWrite(I1, 1);`

  `digitalWrite(I2, 0);`

  `for(int i = 0 ; i < 256 ; i++)`
  `{`
    `analogWrite(enA, i);`
    `delay(10);`
  `}`
  
  `digitalWrite(I1, 0);`

  `digitalWrite(I2, 1);`

  `for(int i = 255 ; i >=0 ; i--)`
  `{`
    `analogWrite(enA, i);`

    `delay(10);`
  `}`
  `delay(100);`
`}`
 
`void EncoderInit()`
`{`
  `//pinMode(encoder0pinA, INPUT);`
  `pinMode(enA, OUTPUT);`
  `pinMode(I1, OUTPUT);`
  `pinMode(I2, OUTPUT);`
  `digitalWrite(I1, 1);`
  `digitalWrite(I2, 0);`
  `attachInterrupt(digitalPinToInterrupt(2), interruptA, CHANGE);`
  `attachInterrupt(digitalPinToInterrupt(3), interruptB, CHANGE);`
`}`
 
`void interruptA()`
`{`
  `prevA = A;`
  `A = digitalRead(encoder0pinA);`
  `if(A == prevB) {`
    `duration--;`
  `}`
  `else duration++;`

  `Serial.print("Pulse:");`
  `Serial.println(_PI_*4.2*(duration / 48.0));`
`}`

`void interruptB()`
`{`
  `prevB = B;`
  `B = digitalRead(encoder0pinB);`
  `if(prevA == B) {`
    `duration++;`
  `}`
  `else duration--;`

  `Serial.print("Pulse:");`
  `Serial.println(_PI_*4.2*(duration / 48.0));`
`}`