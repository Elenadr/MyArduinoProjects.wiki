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
Manejar el servo
# Material necesario
* Ordenador
* Protoboard
* 1 servomotor
* Placa Arduino
* Cables

# Montaje
El montaje es super sencillo. EL cable marrón de mi servo, lo conectamos a tierra del arduino.
El cable rojo, lo conectamos a 5V.
El cable amarillo al pin que queramos, yo h conectado al 8.

# Código Arduino
Importante, incluir la libreria servo.
Después definimos los pines, de RGB.  Y el pin d ela fotoresistencia a A0.
Y utilizamos la librería rgbmood, indicandole los pines definids.
En el void setu, definimos la fotoresistencia como entrada, y configuramos, los tiempos de funcionameinto y el modo en que queremos que funcione el led. Y por último en el void loop, indicamos cuando quereos que se active la lámpara

```c++

Servo servoMotor;

void setup() {

  Serial.begin(9600);
  servoMotor.attach(8);
}

void loop() {
  
  // Desplazamos a la posición 0º
  servoMotor.write(0);
  // Esperamos 1 segundo
  delay(1000);
  
  // Desplazamos a la posición 90º
  servoMotor.write(90);
  // Esperamos 1 segundo
  delay(1000);
  
  // Desplazamos a la posición 180º
  servoMotor.write(180);
  // Esperamos 1 segundo
  delay(1000);
}
```

¡Y ya está! Tenemos un servo que gira, ahora es muy sencillo, pero tambien muy potente. A partir de ahora...
¡Podemos meter movilidad a nuestros proyectos!

Una vez está el código escrito, Verificar/Compilar, si no tenemos errores, conectamos la placa al pc, y una vez que la detecte, subimos el código a esta. 

# Ejemplo de Funcionamiento
Aquí podemos ver cómo funciona. Aunque lo interesante sería meter variaciones en el código para que gire más rápido, más lento, en solo una dirección... a tu gusto ;)

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/servo/WhatsApp%20Video%202021-12-08%20at%2000.34.56.gif?raw=true)

# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Páginas de interés
* [Proyectos interesantes](https://proyectosinteresantes.com/)
* [Led](https://prototipadolab.com/2017/07/25/387/)
* [Arduino](https://www.arduino.cc/)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  

