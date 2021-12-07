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
Crear una lámpara que se encienda al detectar movimiento y cambie los colores, cómo si se tratase de un ambilight.
# Material necesario
* Ordenador
* Protoboard
* 1 Led RGB
* 3 Resistencias 320 Ω
* 1 fotoresistencia
* 1 resistencias de 100 kΩ
* Placa Arduino
* Cables
* Papel 

# Montaje
El montaje general se puede ver en la imagen inferior, aunque como puede que no se entienda exactamente, lo voy a especificar a continuación.
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/reloj_binario/IMG_20211205_192537.jpg?raw=true)
Lo primero es colocar enn la placa el led RGB. L a pata m´sa larga es el cátodo, la pinchamos directamente en tierra. Las otras tres patas las conectamos con un, tres resistencias, una en cada pata de 320 ohmnios y a continuación, un cable rojo, otro verde y otro azul desde la resistencia hasta los pines del arduino, 9, 10 y 11 respectivamente. Ya tenemos el led RGB conectadpo.
Por otro lado, conectamos la fotoresistencia. Una de las patas la conectamos a tierra, y en la otra conectamos un cable que llevamos hasta A0 y una resistencia de 100k. Desde la pata de la resistencia que queda libre, llevamos un cable hasta los 5v de la placa arduino.
Ya tenemos todo para triunfar.


# Código Arduino
Importante, incluir la libreria RGBmood que no está de manera predeterminada en arduiNO.
Después definimos los pines, de RGB.  Y el pin d ela fotoresistencia a A0.
Y utilizamos la librería rgbmood, indicandole los pines definids.
En el void setu, definimos la fotoresistencia como entrada, y configuramos, los tiempos de funcionameinto y el modo en que queremos que funcione el led. Y por último en el void loop, indicamos cuando quereos que se active la lámpara

```c++
#include <RGBMood.h>

int redPin = 9;
int greenPin = 10;
int bluePin = 11;

int ldrPin = A0;

RGBMood mood(redPin, greenPin, bluePin); 


void setup() 
{
  pinMode(ldrPin, INPUT);
  mood.setMode(RGBMood::RANDOM_HUE_MODE);
  mood.setHoldingTime(2000);
  mood.setFadingSteps(150);
  mood.setFadingSpeed(50);
  mood.setHSB(random(359), 255, 255);
}

void loop() 
{
  int ambientLight = analogRead(ldrPin);
  if(ambientLight > 600)
  {
    mood.tick();
  }
  else
  {
    digitalWrite(redPin, LOW);
    digitalWrite(greenPin, LOW);
    digitalWrite(bluePin, LOW);
  }

}
```

¡Y ya está! Cómo ves el código es  sencillo, aunque como todo en programación hay infinitas maneras de hacerlo, está es una que funciona.


Una vez está el código escrito, Verificar/Compilar, si no tenemos errores, conectamos la placa al pc, y una vez que la detecte, subimos el código a esta. Y si todo está bien, los leds se iluminaran, o no en función de la luminosidad que haya en el ambiete. Si se encienden veremos como varían y se degradan mezclandose.

# Ejemplo de Funcionamiento
Aquí podemos ver cómo funciona.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/reloj_binario/VID_20211205_192354%20(online-video-cutter.com).gif?raw=true)

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/reloj_binario/VID_20211205_192437%20(online-video-cutter.com).gif?raw=true)

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Páginas de interés
* [Proyectos interesantes](https://proyectosinteresantes.com/)
* [Led](https://prototipadolab.com/2017/07/25/387/)
* [Arduino](https://www.arduino.cc/)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  

