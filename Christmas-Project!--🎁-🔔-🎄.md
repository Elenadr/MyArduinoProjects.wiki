¡Feliz Navidad! 🎁 🔔 🎄
Actually is almost finished, I have to complete the documentation.

# Índice de contenidos 
* [Objetivo](#objetivo)  
* [Material necesario](#material-necesario)  
* [Montaje](#montaje)  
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
* 4 leds colores //o los que te apetezcan
* 1 botón
* Led RGB
* Servomotor
* Sensor HSR04
* Fotoresistencia
* Resistencia de 10 kΩ
*  resistencias de 330 Ω
* Buzzer
* Arduino
* Cables

# Montaje
El montaje general se puede ver en la imagen inferior, aunque como puede que no se entienda exactamente, lo voy a especificar a continuación.
1. Conexión de los leds y el pulsador.
* Al cátodo de los 8 leds, (pata más corta), se conecta una resistencia de 330, y la otra pata de la resistencia a tierra.
* El anódo de cada led se conecta a un pin de la placa mega(Yo he usado estos pines 13,11,10,9,7,6,5,4)
* A una pata del botón se le conecta una resistencia de 10k, y la otra pata d ela resistencia se conecta a la línea de alimentación.
* A otra pata del pulsador se conecta un cable negro a tierra.
* En las misma pata que la resistencia se conecta un cable al pin 12 de la placa mega.

Se puede ver a continuación la conexión.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.20.19.png?raw=true)

2. Conexión del servo.
* Cable negro a la línea de tierras
* cable rojo a la línea de alimentación
* cable naranja a un pin d ela placa. 
_En tinkercad está cnectado a otro pin. Pero en mi proyecto lo he conectado al pin 17._

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.27.50.png?raw=true)

3. Conexión del sensor de movimiento.
* La pata gnd, la conectamos a la línea de tierra. 
* La pata Vcc se conecta a la línea de alimentación
* La pata Trigger al pin 3 de la placa Mega.
* La pata Echo, al pin 2 de la placa Mega.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.33.07.png?raw=true)

4. Conexión del buzzer.
* La pata positiva del buzzer se conecta a la líne ade tierra
* La pata negativa al pin 8 de la placa mega.
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/Captura%20de%20pantalla%202021-12-23%20a%20las%2013.38.40.png?raw=true)
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220712.jpg?raw=true)

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220718.jpg?raw=true)
5. Conexión del led RGB y de la fotoresistencia.

6. Conexión del potenciómetro.

Despacito y con buena letra, que es fácil liarla.
1. Led rojo
2. Led amarillo
3. Led verde
4. Led azul 
5. Boton
6. Buzzer
7. Servomotor
8. Sensor de movimiento
9. Fotoresistencia
10. Led RGB

Con estas conexiones hechas, ya tenemos todo listo en hardware para que funcione nuestro proyecto, ahora vamos al software.

# Código Arduino


Vamos a empezar con el código, como siempre definimos las constantes que vamos a necesitar. Ojo, que son un puñado. 😂

```c++
//Estrella fugaz
// Incluios las notas musicales
#include "pitches.h"
//Incluimos el servo
#include <Servo.h>
//Incluimos RGBMood
#include <RGBMood.h>
//Definimor el pin del buzzer
#define melodyPin 7
//Definimos los pines del led RGB
int redPin = 9;
int greenPin = 10;
int bluePin = 11;
//Definimos el pin de la fotoresistencia
int ldrPin = A0;
//Modo del led RGB
RGBMood mood(redPin, greenPin, bluePin); 
//Definimos el botón de control
int const button = 2;
//Sensor de movimiento
int const trigPin = 12; //sensor
int const echoPin = 13; //sensor
//Definimos servo y posición de este
Servo myservo;
int pos = 0;
//Definimos el array de leds
int led [] = {3,4,5,6};    // Vector donde se van a declarar los LEDs
int const buzzPin = 7;  //pin del buzzer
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
  // Servo al pin 8
  myservo.attach(8,650,2400);
  //Fotorresistencia -> Entrada
  pinMode(ldrPin, INPUT);
       //Sensor -> Entrada
  pinMode(echoPin, INPUT); 
  
  //Definimos los 4 leds como salida
  for(int x = 0; x<4; x++){
  pinMode(led[x], OUTPUT);   
  } 
  //Buzzer -> Salida
  pinMode(buzzPin, OUTPUT);
  //Sensor -> Salida
  pinMode(trigPin, OUTPUT);  
  //Modos del led RGB
  mood.setMode(RGBMood::RANDOM_HUE_MODE);
  mood.setHoldingTime(2000);
  mood.setFadingSteps(150);
  mood.setFadingSpeed(50);
  mood.setHSB(random(359), 255, 255);
  }
```
Vamos con la chicha en el void loop()

```c++

```
lpkpknbkj
```c++

```

¡Y ya está! Cómo ves el código es  sencillo, aunque como todo en programación hay infinitas maneras de hacerlo, está es una que funciona. En el futuro me gustaría mejorarlo para que mostrase la hora actual en vez de tener que inicializar con una aleatoria.

A continuación el código completo.
```c++

```
Una vez está el código escrito, Verificar/Compilar, si no tenemos errores, conectamos la placa al pc, y una vez que la detecte, subimos el código a esta. Una vez que funcione podemos desconectar el usb y conectarlo a la corriente para darle un toque especial a nuestra decoración navideña. La gente alucina cuando se activa la música y empieza la fiesta.

¡¡Ya tenemos nuestro proyecto navideñooo!!

# Ejemplo de Funcionamiento
Aquí podemos ver cómo funciona.

[![youtube](https://github.com/Elenadr/MyArduinoProjects/blob/main/Christmas_Project/IMG_20211214_220648.jpg?raw=true](https://youtu.be/mSPG6uCfqnE))

[explic](https://youtu.be/mSPG6uCfqnE)

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Páginas de interés
* [Arduino](https://www.arduino.cc/)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  

