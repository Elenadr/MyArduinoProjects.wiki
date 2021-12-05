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
Crear un RELOJ BINARIO.

Hacer un reloj, que muestre la hora, los minutos y los segundos, en números binarios, A TRAVÉS DE LED.
Se iluminaran los leds que conformen la hora, es decir, imaginemos que son las 05:27:59, lo pasamos a binario

00101 : 011011 : 111011
Luego tendremos los leds:
|Led|Estado|
|--|--|
|1 verde|OFF|
|2 verde|OFF
|3 verde|ON
|4 verde|OFF
|5 verde|ON
|1 azul|OFF
|2 azul|ON
|3 azul|ON
|4 azul|OFF
|5 azul|ON
|6 azul|ON
|1 rojo|ON
|2 rojo|ON
|3 rojo|ON
|4 rojo|OFF
|5 rojo|ON
|6 rojo|ON|

Otro ejemplo en imagen y el proceso a la inversa como a través de los leds sacamos la hora:
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/reloj_binario/IMG_20211205_192444.jpg?raw=true)
# Material necesario
* Ordenador
* Protoboard
* 6 leds rojos
* 6 leds azules
* 5 leds verdes
* 17 resistencias de 220 Ω
* Placa Arduino
* Cables

# Montaje
El montaje general se puede ver en la imagen inferior, aunque como puede que no se entienda exactamente, lo voy a especificar a continuación.
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/reloj_binario/IMG_20211205_192537.jpg?raw=true)
Lo primero es colocar los leds en la protoboard, procurando que quepan los 17 en una línea.
Cómo sabemos el cátodo es la pata más corta, y el ánodo la más larga. A los cátodos conectamos la resistencia, y la otra pata de la resistencia la llevamos a la línea negativa de la protoboard, donde con un cable negro, hemos conectado la tierra desde el pin GND de la placa arduino.
Después y ordenadamente, vaamos conectado cables desde el ánodo de cada led hasta el pin correspondiente.
En mi caso:
* Segundos de nuestro reloj -> Leds rojos -> Pines del 2 al 7.
* Minutos de nuestro reloj -> Leds azules -> Pines del 8 al 13.
* Horas de nuestro reloj -> Led verdes -> Pines del A0 al A4.

Con estas conexiones hechas, ya tenemos todo listo en hardware para que funcione nuestro reloj binario, ahora vamos al software.

# Código Arduino
Lo primero que hay que saber, es el número de leds que necesitamos. En el montaje del hardware ya lo hemos adelantado, pero es importante saber por qué.
Para la hora necesitamos 5 leds, si lo pensamos en el día hay un máximo 24 horas. Esto es que representa las horas desde la 00 hasta la 23. Luego el número máximo que representamos es el 23, vamos a pasar el 23 a binario.
El número 23 en binario es, 10111, luego cómo máximo necesitamos 5 dígitos para representarlo. Por eso los 5 leds.
El caso de minutos y segundos es análogo. Podemos tener de 0 a 59, que son un máximo de 60 segundos o minutos.
El número 59 en binario es el 111011. Luego necesitamos un máximo de 6 espacios, es decir leds para representar los minutos y/ o segundos.

Vamos a empezar con el código, como siempre definimos las constantes. segs, mins y hours, definen los pines donde hemos conectado los leds correspondientes a cada cosa. Es importante respetar el orden porque si no la hora que transmitimos no es la que leemos.
Las constantes segsElemens, minElements y hoursElements, se calculan con la función de arduino size of, y es para saber el número de elementos que tenemos en cada constante y más abajo poder recorrer el bucle para configurar como salidas.
Y por último las otras constantes, segundos, minutos, y horas son para almacenar la hora actual e ir actualizando.

```c++
//Definimos ctes
int segs[] = {2, 3, 4, 5, 6, 7};
int mins[] = {8, 9, 10, 11, 12, 13};
int hours[] = {A0, A1, A2, A3, A4};
int segsElements =  sizeof(segs) / 2;
int minsElements =  sizeof(mins) / 2;
int hoursElements =  sizeof(hours) / 2;

int segundos = 0;
int minutos = 9;
int horas = 19;
```
Definimos el void setup(), donde sencillamente vamos a recorrer un bucle para horas, otro para minutos y otro para segundos, y así definimos todos los pines como pines de salida.

```c++
  for (int i = 0; i < segsElements; i++)
  {
    pinMode(segs[i], OUTPUT);
  }
  for (int i = 0; i < minsElements; i++)
  {
    pinMode(mins[i], OUTPUT);
  }
    for (int i = 0; i < hoursElements; i++)
  {
    pinMode(hours[i], OUTPUT);
  }
```
Vamos con la chicha en el void loop()
Si los segundos son más de 59, ponemos los segundos a 0, incrementamos los minutos.
Anidamos un if, dónde comprobamos si los minutos son más que 59, en ese caso ponemos minutos a 0 e incrementamos a 1 la hora. Después anidamos un último if en el que se comprueba si las horas son mayores que 23, en cuyo caso ponemos las horas a cero y no incrementamos nada más por que no tenemos súper horas ;)
```c++
void loop() {
  // put your main code here, to run repeatedly:
  segundos++;
  if (segundos > 59){
    segundos = 0;
    minutos++;
    if (minutos > 59){
      minutos = 0;
      horas++;
      if (horas > 23){
        horas = 0;
      }
     } 
    }
 //Serial.println((char) seconds);
    Serial.print("Hours: ");
    Serial.print(horas);
    Serial.print(" Minutes: ");
    Serial.print(minutos);
    Serial.print(" Seconds: ");
    Serial.println(segundos);
    DisplaySegundos();
    DisplayMinutos();
    DisplayHoras();
    delay(1000);
}
```
But wait... Falta algo, si miramos, hemos creado unas funciones fuera de void loop, y las hemos llamado al final de está. Son displaySeconds, displayMinutes, displayHours. Y con estos nombres, podemos imaginar lo que hacemos dentro de ellas. Actualizar el valor de los bits correspondientes a cada cosa, y mostrarlos. Recorremos un bucle for para ir pasando por cada uno de los leds y encender o apagar según el número que queramos reprensentar.
```c++

void DisplaySegundos() {
  for (int i = 0; i<segsElements; i++)
  {
    int currentSecond = bitRead(segundos, i);
    digitalWrite(segs[i], currentSecond);
  }
}
void DisplayMinutos() {
  for (int i = 0; i<minsElements; i++)
  {
    int currentMinute = bitRead(minutos, i);
    digitalWrite(mins[i], currentMinute);
  }
}
void DisplayHoras() {
  for (int i = 0; i<hoursElements; i++)
  {
    int currentHour = bitRead(horas, i);
    digitalWrite(hours[i], currentHour);
  }
}
```

¡Y ya está! Cómo ves el código es  sencillo, aunque como todo en programación hay infinitas maneras de hacerlo, está es una que funciona. En el futuro me gustaría mejorarlo para que mostrase la hora actual en vez de tener que inicializar con una aleatoria.

A continuación el código completo.
```c++
//Definimos ctes
int segs[] = {2, 3, 4, 5, 6, 7};
int mins[] = {8, 9, 10, 11, 12, 13};
int hours[] = {A0, A1, A2, A3, A4};
int segsElements =  sizeof(segs) / 2;
int minsElements =  sizeof(mins) / 2;
int hoursElements =  sizeof(hours) / 2;

int segundos = 0;
int minutos = 59;
int horas = 19;
//Vamos a definir los leds, como salidas
void setup() {
  // put your setup code here, to run once:
  for (int i = 0; i < segsElements; i++)
  {
    pinMode(segs[i], OUTPUT);
  }
  for (int i = 0; i < minsElements; i++)
  {
    pinMode(mins[i], OUTPUT);
  }
    for (int i = 0; i < hoursElements; i++)
  {
    pinMode(hours[i], OUTPUT);
  }
}

void loop() {
  // put your main code here, to run repeatedly:
  segundos++;
  if (segundos > 59){
    segundos = 0;
    minutos++;
    if (minutos > 59){
      minutos = 0;
      horas++;
      if (horas > 24){
        horas = 0;
      }
     } 
    }
  //00 00 00
  //Serial.println((char) seconds);
    Serial.print("Hours: ");
    Serial.print(horas);
    Serial.print(" Minutes: ");
    Serial.print(minutos);
    Serial.print(" Seconds: ");
    Serial.println(segundos);
    DisplaySegundos();
    DisplayMinutos();
    DisplayHoras();
    delay(1000);
}
void DisplaySegundos() {
  for (int i = 0; i<segsElements; i++)
  {
    int currentSecond = bitRead(segundos, i);
    digitalWrite(segs[i], currentSecond);
  }
}
void DisplayMinutos() {
  for (int i = 0; i<minsElements; i++)
  {
    int currentMinute = bitRead(minutos, i);
    digitalWrite(mins[i], currentMinute);
  }
}
void DisplayHoras() {
  for (int i = 0; i<hoursElements; i++)
  {
    int currentHour = bitRead(horas, i);
    digitalWrite(hours[i], currentHour);
  }
}
```
Una vez está el código escrito, Verificar/Compilar, si no tenemos errores, conectamos la placa al pc, y una vez que la detecte, subimos el código a esta. Y si todo está bien, algunos leds se iluminaran, y los rojos, que son los de los segundos, no pararan de parapadear secuencialmente, iluminandose para representar los segundos del 0 al 59. Para observar cambios en los minutos hay que mirar más detenidamente. Yen las horas de nuevo el cambio es más lento.
Pero funciona, ahora analizaremos.

¡¡Ya tenemos nuestro reloj binariooooo!!

# Ejemplo de Funcionamiento
Aquí podemos ver cómo funciona. Y cuando te pregunten por la calle: 
- perdona, ¿me puedes dar la hora? 
- Sí claro, son las 00110 101010 111000 
😂 😂 😂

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

