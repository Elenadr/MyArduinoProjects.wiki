¡Feliz Navidad! 🎁 🔔 🎄

# Índice de contenidos 
* [Objetivo](#objetivo)  
* [Material necesario](#material-necesario)  
* [Montaje](#montaje)  
* [Flujo del código](#flujo)
* [Código arduino](#código-arduino)  
* [Ejemplo de funcionamiento](#ejemplo-de-funcionamiento)  
* [Autor](#autor)
* [Páginas de interés](#páginas-de-interés)  
* [Licencia](#licencia)
* [Autor](#autor)
* [Páginas de interés](#páginas-de-interés)  
* [Licencia](#licencia)

# Objetivo
El objetivo era hacer algo creativo y llamativo, mezclando y aplicando conocimientos de arduino, que tuviera sonido y movilidad. Además de algo de interacción con el usuario. Todo ello girando alrededor del concepto navidad.
Así que este proyecto, incluye luces que bailan junto a los villancicos que salen de un buzzer.
Este proyecto, tiene un bailarín, que es Santa Clauss. 
Este proyecto tiene luz ambiental. No te cuento más porque, una imagen vale más que mil palabras, y un video, vale aún más. 
✨✨Que empiece la magia ✨✨ 

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220737.jpg?raw=true)

# Material necesario
* Ordenador
* Protoboard
* 8 leds colores //o los que te apetezcan
* 1 botón
* Led RGB
* Servomotor
* Sensor HSR04
* Fotoresistencia
* Resistencia de 10 kΩ
* Resistencias de 330 Ω
* Resistencia de 100 kΩ
* Potenciómetro
* Buzzer
* Arduino
* Cables
* Corcho
* Legos navideños
* Pintura

# Montaje
El montaje general se puede ver abajo del todo, aunque como puede que no se entienda exactamente, y son muchas cosas que conectar, vamos a ir por partes.

### **1. Conexión de los leds y el pulsador.**
* Al cátodo de los 8 leds, (pata más corta), se conecta una resistencia de 330, y la otra pata de la resistencia a tierra.
* El anódo de cada led se conecta a un pin de la placa mega(Yo he usado estos pines 13,11,10,9,7,6,5,4)
* A una pata del botón se le conecta una resistencia de 10k, y la otra pata d ela resistencia se conecta a la línea de alimentación.
* A otra pata del pulsador se conecta un cable negro a tierra.
* En las misma pata que la resistencia se conecta un cable al pin 12 de la placa mega.

Se puede ver a continuación la conexión.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.20.19.png?raw=true)

### **2. Conexión del servo.**
* Cable negro a la línea de tierras.
* Cable rojo a la línea de alimentación.
* Cable naranja a un pin de la placa. 

_En tinkercad está cnectado a otro pin. Pero en mi proyecto lo he conectado al pin 17._

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.27.50.png?raw=true)

### **3. Conexión del sensor de movimiento.**
* La pata gnd, la conectamos a la línea de tierra. 
* La pata Vcc se conecta a la línea de alimentación
* La pata Trigger al pin 3 de la placa Mega.
* La pata Echo, al pin 2 de la placa Mega.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.33.07.png?raw=true)

### **4. Conexión del buzzer.**
* La pata positiva del buzzer se conecta a la líne ade tierra
* La pata negativa al pin 8 de la placa mega.
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.38.40.png?raw=true)


### **5. Conexión del led RGB y de la fotoresistencia.**
* Led RGB:
   * Cátodo a línea de tierra.
   * Pata Red a resistencia de 220, De resitencia hasta pin 14 de placa Mega.
   * Pata Green a resistencia de 220, De resitencia hasta pin 15 de placa Mega.
   * Pata Blue a resistencia de 220, De resitencia hasta pin 16 de placa Mega.
* Fotorresistencia:
   * Una pata a línea de tierras
   * Otra pata a cable hasta pin A0 de placa mega. Y desde la misma, resistencia de 100k, y la otra pata de la resistencia a línea de alimentación

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2014.03.17.png?raw=true)

### **6. Conexión del potenciómetro.**
* Primera pata a la línea de alimentación.
* Segunda pata a la entrada de la placa mega A1
* Tercer pata a tierra

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2014.14.23.png?raw=true)

Ya hemos explicado cada conexión, ahora podemos ver una imagen de cómo hemos conexionado todo en la misma placa para nuestro proyecto. En la segunda imagen vemos el sensor de movimiento.

* Visión general

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220712.jpg?raw=true)

* Sensor movimiento

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220718.jpg?raw=true)

Con estas conexiones hechas, ya tenemos todo listo en hardware para que funcione nuestro proyecto, ahora vamos al software.

# Flujo

En esta imagen se muestra el flujo del código.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Documento%20sin%20ti%CC%81tulo(2)_page-0001.jpg?raw=true)

# Código Arduino

Vamos a empezar con el código, como siempre definimos las constantes que vamos a necesitar. Ojo, que son un puñado. 😂

```c++

// Incluios las notas musicales
#include "pitches.h"
//Incluimos el servo
#include <Servo.h>
//Incluimos RGBMood
#include <RGBMood.h>
//Definimor el pin del buzzer
#define melodyPin 8
//Definimos los pines del led RGB
int redPin = 14;
int greenPin = 15;
int bluePin = 16;
//Definimos el pin de la fotoresistencia
int ldrPin = A0;
//Modo del led RGB
RGBMood mood(redPin, greenPin, bluePin); 
//Definimos el botón de control
int const button = 12;
int const powerButton = 39;
//Sensor de movimiento
int const trigPin = 3; //sensor
int const echoPin = 2; //sensor
//Definimos servo y posición de este
Servo myservo;
int pos = 0;
//Variable donde almacenaremos el valor del potenciometro
long valor;

//Definimos el array de leds
int led [] = {13,11,10,9,7,6,5,4};  
int lectura = LOW;
// Vector donde se van a declarar los LEDs
int const buzzPin = 8;  //pin del buzzer
//Definimos notas y tempo d eprimera canción
int melody[] = {
  NOTE_E5, NOTE_E5, NOTE_E5,
  NOTE_E5, NOTE_E5, NOTE_E5,
  NOTE_E5, NOTE_G5, NOTE_C5, NOTE_D5,
  NOTE_E5,
  NOTE_F5, NOTE_F5, NOTE_F5, NOTE_F5,
  NOTE_F5, NOTE_E5, NOTE_E5, NOTE_E5, NOTE_E5,
  NOTE_E5, NOTE_D5, NOTE_D5, NOTE_E5,
  NOTE_D5, NOTE_G5
};

int tempo[] = {
  8, 8, 4,
  8, 8, 4,
  8, 8, 8, 8,
  2,
  8, 8, 8, 8,
  8, 8, 8, 16, 16,
  8, 8, 8, 8,
  4, 4
};

// We wish you a merry Christmas
//Definimos notas y tempo de segunda canción
int wish_melody[] = {
  NOTE_B3, 
  NOTE_F4, NOTE_F4, NOTE_G4, NOTE_F4, NOTE_E4,
  NOTE_D4, NOTE_D4, NOTE_D4,
  NOTE_G4, NOTE_G4, NOTE_A4, NOTE_G4, NOTE_F4,
  NOTE_E4, NOTE_E4, NOTE_E4,
  NOTE_A4, NOTE_A4, NOTE_B4, NOTE_A4, NOTE_G4,
  NOTE_F4, NOTE_D4, NOTE_B3, NOTE_B3,
  NOTE_D4, NOTE_G4, NOTE_E4,
  NOTE_F4
};

int wish_tempo[] = {
  4,
  4, 8, 8, 8, 8,
  4, 4, 4,
  4, 8, 8, 8, 8,
  4, 4, 4,
  4, 8, 8, 8, 8,
  4, 4, 8, 8,
  4, 4, 4,
  2
};

// Santa Claus is coming to town
//Definimos notas y tempo de tercera canción
int santa_melody[] = {
  NOTE_G4,
  NOTE_E4, NOTE_F4, NOTE_G4, NOTE_G4, NOTE_G4,
  NOTE_A4, NOTE_B4, NOTE_C5, NOTE_C5, NOTE_C5,
  NOTE_E4, NOTE_F4, NOTE_G4, NOTE_G4, NOTE_G4,
  NOTE_A4, NOTE_G4, NOTE_F4, NOTE_F4,
  NOTE_E4, NOTE_G4, NOTE_C4, NOTE_E4,
  NOTE_D4, NOTE_F4, NOTE_B3,
  NOTE_C4
};

int santa_tempo[] = {
  8,
  8, 8, 4, 4, 4,
  8, 8, 4, 4, 4,
  8, 8, 4, 4, 4,
  8, 8, 4, 2,
  4, 4, 4, 4,
  4, 2, 4,
  1
};
```
Definimos en el void setup(), las salidas, las entradas y el modo del RGB.

```c++
void setup(void)
  {
  Serial.begin(9600);
  //Botón -> Entrada
  pinMode(button, INPUT);
   //Botón -> aCTIVACION
  pinMode(powerButton, INPUT);  
  // Servo al pin 8
  myservo.attach(17,650,2400);
  //Fotorresistencia -> Entrada
  pinMode(ldrPin, INPUT);
       //Sensor -> Entrada
  pinMode(echoPin, INPUT); 
  
  //Definimos los 4 leds como salida
  for(int x = 0; x<8; x++){
  pinMode(led[x], OUTPUT);   
  } 
  //Buzzer -> Salida
  pinMode(buzzPin, OUTPUT);
  //Sensor -> Salida
  pinMode(trigPin, OUTPUT);  
  //Modos del led RGB
  mood.setMode(RGBMood::RANDOM_HUE_MODE);
  mood.setHoldingTime(4000);  // Keep the same color for 4 seconds before fading again.
  mood.setFadingSteps(150);   // Fade with 150 steps.
  mood.setFadingSpeed(50);    // Each step last 50ms. A complete fade takes 50*150 = 7.5 seconds
  mood.setHSB(random(359), 255, 255); // Random hue mode only change the hue so we first set the saturation and brightness to what we want.
  }
 
```
Vamos con la chicha en el void loop().
Lo primero leermos el valor del potenciometro, ya que segun estó activamos el sensor de movimiento y el led RGB, o no.
Si el valor del potenciometro se encuentra entre 50 y 1024, comprobamos la luz ambiental. Si es mayor que 600 (el ambiente está oscuro), activamos el led rbg. Si no es así, apagamos el led RGB. 
Hemos metido trazas en el código para leer potenciómetro y fotoresistencia. Tenemos varios casos:
* Potenciómetro apagado (valores mayores de 0 a  y menores de 50 del potenciómetro)
  * Led RGB -> APAGADO
  * Sensor de movimiento -> APAGADO
* Potenciómetro encendido (valores mayores de 50 y menores de 1024 del potenciómetro)
  * Sensor de movimiento -> ENCENDIDO
     * Luz ambiente entre valores de 0 y 600 (claridad, hay suficiente luz ambiente) -> Led RGB APAGADO


![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2014.38.07.png?raw=true)

     * Luz ambiente con valores mayores de 600 (oscuridad) -> Led RGB ENCENDIDO

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2014.39.32.png?raw=true)

Independientemente del potenciómetro, leemos el pulsador, todo el rato, si alguien lo pulsa, se reproducen los tres villancicos seguidos. En caso contrario, no hace nada, a no ser que se encienda el potenciómetro.
En cualquier caso en la sección de [flujo](#flujo) se puede consultar cómo funciona.

```c++
void loop(){
    // leemos del pin A0 valor
  valor = analogRead(A1);
 
 int ambientLight = analogRead(ldrPin);
  Serial.print("La luz es = ");
  Serial.println(ambientLight);
 if (valor > 50 && valor < 1024 ){
    mood.tick();
     if (ambientLight > 600){
   mood.tick();
 }else{
    digitalWrite(redPin, LOW);
    digitalWrite(greenPin, LOW);
    digitalWrite(bluePin, LOW);
 }
  //Imprimimos por el monitor serie
  Serial.print("El valor es = ");
  Serial.println(valor);
  delay(100);
    int duration, distance;
    // Output pulse with 1ms width on trigPin
    digitalWrite(trigPin, HIGH);
    delay(1);
    digitalWrite(trigPin, LOW);
    // Measure the pulse input in echo pin
    duration = pulseIn(echoPin, HIGH);
    // Distance is half the duration devided by 29.1 (from datasheet)
    distance = (duration/2) / 29.1;
    // if distance less than 0.5 meter and more than 0 (0 or less means over range)

Serial.print("Distancia = ");
  Serial.println(distance);
    if (distance <= 30 && distance >= 0) {
     digitalWrite(buzzPin, HIGH);
     sing(1);
       digitalWrite(led[1], LOW);
       digitalWrite(led[3], LOW);
       digitalWrite(led[6], LOW);
       digitalWrite(led[4], LOW);
    }else if  (distance >= 31 && distance <= 60 ){ 
     sing(2); 
       digitalWrite(led[1], LOW);
       digitalWrite(led[3], LOW);
       digitalWrite(led[6], LOW);
       digitalWrite(led[4], LOW);
    }else if (distance >= 61 && distance <= 100 ){
     sing(3); 
       digitalWrite(led[1], LOW);
       digitalWrite(led[3], LOW);
       digitalWrite(led[6], LOW);
       digitalWrite(led[4], LOW);
    } else {
    // Don't buzz
      digitalWrite(buzzPin, LOW);
    }
  // Waiting 60 ms won't hurt any one
  delay(60);
   }else{
      digitalWrite(redPin, LOW);
    digitalWrite(greenPin, LOW);
    digitalWrite(bluePin, LOW);
 }
  int buttonState = digitalRead(button);
 Serial.println(buttonState);
  if (buttonState == LOW){
     digitalWrite(buzzPin, HIGH);
     sing(1);
     sing(2);
     sing(3);
     digitalWrite(led[1], LOW);
     digitalWrite(led[3], LOW);
     digitalWrite(led[6], LOW);
     digitalWrite(led[4], LOW);
  }
}
```
En estos dos void, vois sing y void buzz, reproucimos las canciones, y en cada nota músical encendemos y apagamos los leds y movemos a santa. Así conseguimos que todo funcione al ritmo de la música.

```c++
// Void de canciones
void sing(int s) {

  song = s;
int pos = 70;
  if (song == 3) {

    Serial.println(" 'We wish you a Merry Christmas'");
    int size = sizeof(wish_melody) / sizeof(int);
    for (int thisNote = 0; thisNote < size; thisNote++) {
      //En cada nota movemos servo y festival luces
      digitalWrite(led[0], HIGH); 
      //turn the LED off by making the voltage LOW
      digitalWrite(led[1], LOW);
      digitalWrite(led[2], HIGH);
      digitalWrite(led[3], LOW); 
     digitalWrite(led[7], HIGH);
     digitalWrite(led[6], LOW);
     digitalWrite(led[5], HIGH);
     digitalWrite(led[4], LOW);
      myservo.write(pos);
      pos = pos - 6;// 
      int noteDuration = 1000 / wish_tempo[thisNote];
      buzz(melodyPin, wish_melody[thisNote], noteDuration);
      int pauseBetweenNotes = noteDuration * 1.30;
      delay(pauseBetweenNotes);
      // stop the tone playing:
      buzz(melodyPin, 0, noteDuration);

    }
  } else if (song == 2) {
    Serial.println(" 'Santa Claus is coming to town'");
    int size = sizeof(santa_melody) / sizeof(int);
    for (int thisNote = 0; thisNote < size; thisNote++) {
       //En cada nota movemos servo y festival luces
      digitalWrite(led[0], HIGH);  
      digitalWrite(led[1], LOW);
      digitalWrite(led[2], HIGH);
      digitalWrite(led[3], LOW);
     digitalWrite(led[7], HIGH);
     digitalWrite(led[6], LOW);
     digitalWrite(led[5], HIGH);
     digitalWrite(led[4], LOW);
      myservo.write(pos);
      pos = pos - 6;// 
      Serial.println(pos);
      int noteDuration = 900 / santa_tempo[thisNote];
      buzz(melodyPin, santa_melody[thisNote], noteDuration);
      int pauseBetweenNotes = noteDuration * 1.30;
      delay(pauseBetweenNotes);
      // stop the tone playing:
      buzz(melodyPin, 0, noteDuration);
    }
  } else {

    Serial.println(" 'Jingle Bells'");
    int size = sizeof(melody) / sizeof(int);
    for (int thisNote = 0; thisNote < size; thisNote++) {
      //En cada nota movemos servo y festival luces
      digitalWrite(led[0], HIGH);
      digitalWrite(led[1], LOW);
      digitalWrite(led[2], HIGH);
      digitalWrite(led[3], LOW); 
     digitalWrite(led[7], HIGH);
     digitalWrite(led[6], LOW);
     digitalWrite(led[5], HIGH);
     digitalWrite(led[4], LOW);
      myservo.write(pos);
      pos = pos - 6;
      
      int noteDuration = 1000 / tempo[thisNote];
      buzz(melodyPin, melody[thisNote], noteDuration);
      int pauseBetweenNotes = noteDuration * 1.30;
      delay(pauseBetweenNotes);
      // stop the tone playing:
      buzz(melodyPin, 0, noteDuration);
    }
  }
}

void buzz(int targetPin, long frequency, long length) {

  long delayValue = 1000000 / frequency / 2; // calculate the delay value between transitions
  //// 1 second's worth of microseconds, divided by the frequency, then split in half since
  //// there are two phases to each cycle
  long numCycles = frequency * length / 1000; // calculate the number of cycles for proper timing
  //// multiply frequency, which is really cycles per second, by the number of seconds to
  //// get the total number of cycles to produce
  for (long i = 0; i < numCycles; i++) { // for the calculated length of time...
    digitalWrite(targetPin, HIGH); // write the buzzer pin high to push out the diaphram
    delayMicroseconds(delayValue); // wait for the calculated delay value
    digitalWrite(targetPin, LOW); // write the buzzer pin low to pull back the diaphram
    delayMicroseconds(delayValue); // wait again or the calculated delay value
  }

  digitalWrite(led[0], LOW);   
  digitalWrite(led[1], HIGH);
  digitalWrite(led[2], LOW); 
  digitalWrite(led[3], HIGH);
  digitalWrite(led[7], LOW);
  digitalWrite(led[6], HIGH);
  digitalWrite(led[5], LOW);
  digitalWrite(led[4], HIGH);
  myservo.write(pos);
  pos = pos + 6;// 

}
```

¡Y ya está! Cómo ves el código es  sencillo, aunque como todo en programación hay infinitas maneras de hacerlo, está es una que funciona. 

A continuación el código completo.
```c++
// Incluios las notas musicales
#include "pitches.h"
//Incluimos el servo
#include <Servo.h>
//Incluimos RGBMood
#include <RGBMood.h>
//Definimor el pin del buzzer
#define melodyPin 8
//Definimos los pines del led RGB
int redPin = 14;
int greenPin = 15;
int bluePin = 16;
//Definimos el pin de la fotoresistencia
int ldrPin = A0;
//Modo del led RGB
RGBMood mood(redPin, greenPin, bluePin); 
//Definimos el botón de control
int const button = 12;
int const powerButton = 39;
//Sensor de movimiento
int const trigPin = 3; //sensor
int const echoPin = 2; //sensor
//Definimos servo y posición de este
Servo myservo;
int pos = 0;
//Variable donde almacenaremos el valor del potenciometro
long valor;

//Definimos el array de leds
int led [] = {13,11,10,9,7,6,5,4};  
int lectura = LOW;
// Vector donde se van a declarar los LEDs
int const buzzPin = 8;  //pin del buzzer
//Definimos notas y tempo d eprimera canción
int melody[] = {
  NOTE_E5, NOTE_E5, NOTE_E5,
  NOTE_E5, NOTE_E5, NOTE_E5,
  NOTE_E5, NOTE_G5, NOTE_C5, NOTE_D5,
  NOTE_E5,
  NOTE_F5, NOTE_F5, NOTE_F5, NOTE_F5,
  NOTE_F5, NOTE_E5, NOTE_E5, NOTE_E5, NOTE_E5,
  NOTE_E5, NOTE_D5, NOTE_D5, NOTE_E5,
  NOTE_D5, NOTE_G5
};

int tempo[] = {
  8, 8, 4,
  8, 8, 4,
  8, 8, 8, 8,
  2,
  8, 8, 8, 8,
  8, 8, 8, 16, 16,
  8, 8, 8, 8,
  4, 4
};

// We wish you a merry Christmas
//Definimos notas y tempo de segunda canción
int wish_melody[] = {
  NOTE_B3, 
  NOTE_F4, NOTE_F4, NOTE_G4, NOTE_F4, NOTE_E4,
  NOTE_D4, NOTE_D4, NOTE_D4,
  NOTE_G4, NOTE_G4, NOTE_A4, NOTE_G4, NOTE_F4,
  NOTE_E4, NOTE_E4, NOTE_E4,
  NOTE_A4, NOTE_A4, NOTE_B4, NOTE_A4, NOTE_G4,
  NOTE_F4, NOTE_D4, NOTE_B3, NOTE_B3,
  NOTE_D4, NOTE_G4, NOTE_E4,
  NOTE_F4
};

int wish_tempo[] = {
  4,
  4, 8, 8, 8, 8,
  4, 4, 4,
  4, 8, 8, 8, 8,
  4, 4, 4,
  4, 8, 8, 8, 8,
  4, 4, 8, 8,
  4, 4, 4,
  2
};

// Santa Claus is coming to town
//Definimos notas y tempo de tercera canción
int santa_melody[] = {
  NOTE_G4,
  NOTE_E4, NOTE_F4, NOTE_G4, NOTE_G4, NOTE_G4,
  NOTE_A4, NOTE_B4, NOTE_C5, NOTE_C5, NOTE_C5,
  NOTE_E4, NOTE_F4, NOTE_G4, NOTE_G4, NOTE_G4,
  NOTE_A4, NOTE_G4, NOTE_F4, NOTE_F4,
  NOTE_E4, NOTE_G4, NOTE_C4, NOTE_E4,
  NOTE_D4, NOTE_F4, NOTE_B3,
  NOTE_C4
};

int santa_tempo[] = {
  8,
  8, 8, 4, 4, 4,
  8, 8, 4, 4, 4,
  8, 8, 4, 4, 4,
  8, 8, 4, 2,
  4, 4, 4, 4,
  4, 2, 4,
  1
};

void setup(void)
  {
  Serial.begin(9600);
  //Botón -> Entrada
  pinMode(button, INPUT);
   //Botón -> aCTIVACION
  pinMode(powerButton, INPUT);  
  // Servo al pin 8
  myservo.attach(17,650,2400);
  //Fotorresistencia -> Entrada
  pinMode(ldrPin, INPUT);
       //Sensor -> Entrada
  pinMode(echoPin, INPUT); 
  
  //Definimos los 4 leds como salida
  for(int x = 0; x<8; x++){
  pinMode(led[x], OUTPUT);   
  } 
  //Buzzer -> Salida
  pinMode(buzzPin, OUTPUT);
  //Sensor -> Salida
  pinMode(trigPin, OUTPUT);  
  //Modos del led RGB
  mood.setMode(RGBMood::RANDOM_HUE_MODE);
  mood.setHoldingTime(4000);  // Keep the same color for 4 seconds before fading again.
  mood.setFadingSteps(150);   // Fade with 150 steps.
  mood.setFadingSpeed(50);    // Each step last 50ms. A complete fade takes 50*150 = 7.5 seconds
  mood.setHSB(random(359), 255, 255); // Random hue mode only change the hue so we first set the saturation and brightness to what we want.
  }
 
void loop(){
    // leemos del pin A0 valor
  valor = analogRead(A1);
 
 int ambientLight = analogRead(ldrPin);
  Serial.print("La luz ambiente tiene un valor de = ");
  Serial.println(ambientLight);
    //Imprimimos por el monitor serie
  Serial.print("El valor del potenciómetro es = ");
  Serial.println(valor);
  delay(100);
 if (valor > 50 && valor < 1024 ){
    mood.tick();
     if (ambientLight > 600){
   mood.tick();
 }else{
    digitalWrite(redPin, LOW);
    digitalWrite(greenPin, LOW);
    digitalWrite(bluePin, LOW);
 }

    int duration, distance;
    // Output pulse with 1ms width on trigPin
    digitalWrite(trigPin, HIGH);
    delay(1);
    digitalWrite(trigPin, LOW);
    // Measure the pulse input in echo pin
    duration = pulseIn(echoPin, HIGH);
    // Distance is half the duration devided by 29.1 (from datasheet)
    distance = (duration/2) / 29.1;
    // if distance less than 0.5 meter and more than 0 (0 or less means over range)

  Serial.print("Distancia = ");
  Serial.println(distance);
    if (distance <= 30 && distance >= 0) {
     digitalWrite(buzzPin, HIGH);
     sing(1);
       digitalWrite(led[1], LOW);
       digitalWrite(led[3], LOW);
       digitalWrite(led[6], LOW);
       digitalWrite(led[4], LOW);
    }else if  (distance >= 31 && distance <= 60 ){ 
     sing(2); 
       digitalWrite(led[1], LOW);
       digitalWrite(led[3], LOW);
       digitalWrite(led[6], LOW);
       digitalWrite(led[4], LOW);
    }else if (distance >= 61 && distance <= 100 ){
     sing(3); 
       digitalWrite(led[1], LOW);
       digitalWrite(led[3], LOW);
       digitalWrite(led[6], LOW);
       digitalWrite(led[4], LOW);
    } else {
    // Don't buzz
      digitalWrite(buzzPin, LOW);
    }
  // Waiting 60 ms won't hurt any one
  delay(60);
   }else{
      digitalWrite(redPin, LOW);
    digitalWrite(greenPin, LOW);
    digitalWrite(bluePin, LOW);
 }
  int buttonState = digitalRead(button);
 Serial.println(buttonState);
  if (buttonState == LOW){
     digitalWrite(buzzPin, HIGH);
     sing(1);
     sing(2);
     sing(3);
     digitalWrite(led[1], LOW);
     digitalWrite(led[3], LOW);
     digitalWrite(led[6], LOW);
     digitalWrite(led[4], LOW);
  }
}

int song = 0;

// Void de canciones
void sing(int s) {

  song = s;
int pos = 70;
  if (song == 3) {

    Serial.println(" 'We wish you a Merry Christmas'");
    int size = sizeof(wish_melody) / sizeof(int);
    for (int thisNote = 0; thisNote < size; thisNote++) {
      //En cada nota movemos servo y festival luces
      digitalWrite(led[0], HIGH); 
      //turn the LED off by making the voltage LOW
      digitalWrite(led[1], LOW);
      digitalWrite(led[2], HIGH);
      digitalWrite(led[3], LOW); 
     digitalWrite(led[7], HIGH);
     digitalWrite(led[6], LOW);
     digitalWrite(led[5], HIGH);
     digitalWrite(led[4], LOW);
      myservo.write(pos);
      pos = pos - 6;// 
      int noteDuration = 1000 / wish_tempo[thisNote];
      buzz(melodyPin, wish_melody[thisNote], noteDuration);
      int pauseBetweenNotes = noteDuration * 1.30;
      delay(pauseBetweenNotes);
      // stop the tone playing:
      buzz(melodyPin, 0, noteDuration);

    }
  } else if (song == 2) {
    Serial.println(" 'Santa Claus is coming to town'");
    int size = sizeof(santa_melody) / sizeof(int);
    for (int thisNote = 0; thisNote < size; thisNote++) {
       //En cada nota movemos servo y festival luces
      digitalWrite(led[0], HIGH);  
      digitalWrite(led[1], LOW);
      digitalWrite(led[2], HIGH);
      digitalWrite(led[3], LOW);
     digitalWrite(led[7], HIGH);
     digitalWrite(led[6], LOW);
     digitalWrite(led[5], HIGH);
     digitalWrite(led[4], LOW);
      myservo.write(pos);
      pos = pos - 6;// 
      Serial.println(pos);
      int noteDuration = 900 / santa_tempo[thisNote];
      buzz(melodyPin, santa_melody[thisNote], noteDuration);
      int pauseBetweenNotes = noteDuration * 1.30;
      delay(pauseBetweenNotes);
      // stop the tone playing:
      buzz(melodyPin, 0, noteDuration);
    }
  } else {

    Serial.println(" 'Jingle Bells'");
    int size = sizeof(melody) / sizeof(int);
    for (int thisNote = 0; thisNote < size; thisNote++) {
      //En cada nota movemos servo y festival luces
      digitalWrite(led[0], HIGH);
      digitalWrite(led[1], LOW);
      digitalWrite(led[2], HIGH);
      digitalWrite(led[3], LOW); 
     digitalWrite(led[7], HIGH);
     digitalWrite(led[6], LOW);
     digitalWrite(led[5], HIGH);
     digitalWrite(led[4], LOW);
      myservo.write(pos);
      pos = pos - 6;
      
      int noteDuration = 1000 / tempo[thisNote];
      buzz(melodyPin, melody[thisNote], noteDuration);
      int pauseBetweenNotes = noteDuration * 1.30;
      delay(pauseBetweenNotes);
      // stop the tone playing:
      buzz(melodyPin, 0, noteDuration);
    }
  }
}

void buzz(int targetPin, long frequency, long length) {

  long delayValue = 1000000 / frequency / 2; // calculate the delay value between transitions
  //// 1 second's worth of microseconds, divided by the frequency, then split in half since
  //// there are two phases to each cycle
  long numCycles = frequency * length / 1000; // calculate the number of cycles for proper timing
  //// multiply frequency, which is really cycles per second, by the number of seconds to
  //// get the total number of cycles to produce
  for (long i = 0; i < numCycles; i++) { // for the calculated length of time...
    digitalWrite(targetPin, HIGH); // write the buzzer pin high to push out the diaphram
    delayMicroseconds(delayValue); // wait for the calculated delay value
    digitalWrite(targetPin, LOW); // write the buzzer pin low to pull back the diaphram
    delayMicroseconds(delayValue); // wait again or the calculated delay value
  }

  digitalWrite(led[0], LOW);   
  digitalWrite(led[1], HIGH);
  digitalWrite(led[2], LOW); 
  digitalWrite(led[3], HIGH);
  digitalWrite(led[7], LOW);
  digitalWrite(led[6], HIGH);
  digitalWrite(led[5], LOW);
  digitalWrite(led[4], HIGH);
  myservo.write(pos);
  pos = pos + 6;// 

}
```
Una vez está el código escrito, Verificar/Compilar, si no tenemos errores, conectamos la placa al pc, y una vez que la detecte, subimos el código a esta. Una vez que funcione podemos desconectar el usb y conectarlo a la corriente.
Además si te sientes creativo como yo, puedes montar tu propio mini poblado navideño para darle un toque especial a nuestra decoración navideña. La gente alucina cuando se activa la música y empieza la fiesta.
Yo he usado, corcho, y lo he pintado con temperas para darle color, además le he puesto unos marcos de madera. También he usado un arbol de navidad de lego y un santa clauss de lego, y papel de seda, para hacer la lámpara/árbol que rodea el led RGB. Ha quedado muy vistoso.
Por último unas fotos para personalizarlo.
¡Este año, el christmas de esta casa se ha hecho con arduino, y tiene movimiento y mucho color!¡
¡Felz navidad y prospero año nuevo!! 🤗🤗

¡¡Ya tenemos nuestro proyecto navideñooo!!

# Ejemplo de Funcionamiento
Aquí podemos ver cómo funciona. ¡Pincha la imagen y viaja a youtube para empaparte de espíritu navideño!


[![youtube](https://github.com/Elenadr/MyArduinoProjects/blob/main/Sensor_buzz/WhatsApp%20Video%202021-12-08%20at%2019.36.47.gif?raw=true)](https://youtu.be/mSPG6uCfqnE)

Aquí te explico cómo he hecho todas las conexiones. ¡Pincha la imagen y viaja a youtube!
[![youtube](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220817.jpg?raw=true)](https://youtu.be/UKbrxsif0GM)

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Páginas de interés
* [Arduino](https://www.arduino.cc/)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  

