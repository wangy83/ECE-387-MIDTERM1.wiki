void soundAlarm(int c) { 
for (x=0 ; x<c; x++) {           //This controls the number of times it sounds**

tone(buzzerPin, 1000, 1000); // High tone (pin, the tone, how long)

delay(1000); // delay for 1 second

tone(buzzerPin, 800, 1000); // Low tone (pin, the tone, how long)

delay(1000); //delay for 1 second


}

//This code is let the buzzer make sounds