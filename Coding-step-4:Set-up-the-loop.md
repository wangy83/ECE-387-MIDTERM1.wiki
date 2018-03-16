void loop() { 
  long duration, inches;

digitalWrite(11,LOW);

//gives the arduino a command. LOW means off, and HIGH means on

delayMicroseconds(2);

//makes the arduino wait before doing the next command

digitalWrite(11,HIGH);

delayMicroseconds(5);

digitalWrite(11,LOW);

duration = pulseIn(12,HIGH);

//Telling the output to read the input ping which is 11

inches = duration / 74/ 2;

Serial.println(inches);

delay(10);

if(inches < 5){  //the inches can be rewrite as any distance you want

digitalWrite(7,LOW); //(Green light is low)
digitalWrite(8,HIGH); //(Red light is high)

}

if(inches > 5){

digitalWrite(7,HIGH);//(Green light is high)
digitalWrite(8,LOW);//(Red light is low)


soundAlarm(3); // Sound alarm sound 3 times

}}