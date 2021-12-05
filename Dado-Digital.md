# Índice de contenidos 
* [1. Objetivo](#objetivo)  
* [2. Material necesario](#material-necesario)  
* [3. Montaje](#montaje)  
* [4. Código arduino](#código-arduino)  
* [5. Ejemplo de funcionamiento](#ejemplo-de-funcionamiento)  
* [Autor](#autor)
* [Páginas de interés](#páginas-de-interés)  
* [Licencia](#licencia)
* [Autor](#autor)
* [Páginas de interés](#páginas-de-interés)  
* [Licencia](#licencia)

# 1. Objetivo
Crear un dado digital.

Con un display de 7 segmentos y un botón, conseguir, que cada vez que se pulse el botón salga un número aleatorio por el display del 1 al 6.

# 2. Material necesario
* Ordenador
* Protoboard
* Display de 7 segmentos (el mío es de cátodo simple)
* Botón
* Placa Arduino
* 1 Resistencia 220 Ω
* 1 Resistencia 10 kΩ
* Cables

# 3. Montaje
El montaje general se puede ver en la imagen superior, aunque como puede que no se entienda exactamente, lo voy a especificar a continuación.
Lo primero que yo he hecho es conectar la tierra y la corriente. LLevando en la placa arduino, un cable rojo, desde 5V hasta la línea positiva de la protoboard.
Por otra parte, un cable negro desde el pin GND en la placa, que es la tierra o la masa, hasta la línea negativa de la protoboard.
A continuación he procedido a hacer las conexiones del botón. Es sencillo. Una pata del botón la conectamos a la línea de la corriente de la protoboard. En la otra pata, conectamos una resistencia de 220, y la conectamos también a tierra. Donde está la resistencia conectada al botón, enganchamos otro cable hasta el pin 2 de la placa arduino.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/DadoDigital/general.jpeg)
En cuánto al display de 7 segmentos, el que se ha usado es de cátodo simple, si fuera de ánodo simple, habría que conectar de otra manera.
En la imagen podemos ver los pines qué es cada pin en el display.

 
![](https://github.com/Elenadr/MyArduinoProjects/blob/main/DadoDigital/display-7-segmentos-led-azul-catodo-comun-14mm-056-pulgadas.jpeg?raw=true)


La conexión que nosotros hemos hecho en orden:

* Pin 1 del Display -> Pin 7 de la placa
* Pin 2 del Display -> Pin 6 de la placa
* Pin 3 del Display -> Resistencia de 10 k -> Resistencia a tierra
* Pin 4 del Display -> Pin 5 de la placa
* Pin 5 del Display -> Pin 10 de la placa
* Pin 6 del Display -> Pin 4 de la placa
* Pin 7 del Display -> Pin 3 de la placa
* Pin 8 del Display -> Nada
* Pin 9 del Display -> Pin 8 de la placa
* Pin 10 del Display -> Pin 9 de la placa

Con estas conexiones hechas, ya tenemos todo listo en hardware para que funcione nuestro dado digital, ahora vamos al software.

# 4. Código Arduino
Lo primero que hay que saber, ya que es relevante para mostrar los números correctamente es que se trata de un display de cátodo simple.
La siguiente tabla muestra los números para este tipo de display.
|Número|a|b|c|d|e|f|g|
|--|--|--|--|--|--|--|--|
|1|1|1|1|1|1|0|0|
|1|0|1|1|0|0|0|0|
|2|1|1|0|1|1|0|1|
|3|1|1|1|1|0|0|1|
|4|0|1|1|0|0|1|1|
|5|1|0|1|1|0|1|1|
|6|1|0|1|1|1|1|1|
|7|1|1|1|0|0|0|0|
|8|1|1|1|1|1|1|1|
|9|1|1|1|0|0|1|1|

Aunque para este caso solo necesitamos los números del 1 al 6, se ha dejado la tabla completa.
Ahora, ya tenemos todas las variables para comenzar a escribir nuestro código. Lo primero, definir nuestro pulsador, que como sabemos lo enchufamos al pin 2. ```#define PULSADOR 2```, después en un array multidimensional, inclumos la información de la tabla de arriba. Veras que hay una columna más y que en todos los casos está a cero, esa es la tierra.

```swift
byte  numero[10][8] =
{
  { 1, 1, 1, 1, 1, 1, 0, 0 }, // 0
  { 0, 1, 1, 0, 0, 0, 0, 0 }, // 1
  { 1, 1, 0, 1, 1, 0, 1, 0 }, // 2
  { 1, 1, 1, 1, 0, 0, 1, 0 }, // 3
  { 0, 1, 1, 0, 0, 1, 1, 0 }, // 4
  { 1, 0, 1, 1, 0, 1, 1, 0 }, // 5
  { 1, 0, 1, 1, 1, 1, 1, 0 }, // 6
  { 1, 1, 1, 0, 0, 0, 0, 0 }, // 7
  { 1, 1, 1, 1, 1, 1, 1, 0 }, // 8
  { 1, 1, 1, 0, 0, 1, 1, 0 } // 9
};
```
Definimos el void setup(), la primera función a ejecutar para inicializar a salida los pines del display de siete segmentos
Esta instrucción de abajo, le indica al Arduino que inicie comunicación con la computadora (o cualquier dispositivo conectado a los pines RX y TX) con una velocidad de comunicación serial de 9600 bits por segundo (baudios)
```swift
void setup() {
  // Iniciamos el monitor serie
  Serial.begin(9600);
```
Definimos el display de 7 segmentos como salida y el botón como entrada.
```swift 
  // Ponemos los pines de los segmentos en modo OUTPUT (salida)
  for (int i = 2; i < 10; i++)
  {
    pinMode(i, OUTPUT);
  }
 
  // Ponemos el pin del pulsador en modo INPUT (entradda)
  pinMode(PULSADOR, INPUT);
```

randomSeed(seed). Especifica un valor o semilla como el punto de inicio para la función random(). Es decir para conseguir la aletoriedad.
```swift
  randomSeed(analogRead(A0));
}
```
Vamos con la chicha en el void loop()
Leemos el pulsador, si está en HIGH, es decir pulsado, generamos un número aleatorio entre 1 y 6, y lo mostramos por el display, poniendo a uno los segmentos apropiados para cada número.
```swift
void loop() {
  // Leemos el valor del pulsador
  int valor = digitalRead(PULSADOR);
 
  // Si está pulsado
  if (valor == HIGH)
  {
 
    //Genera un numero aleatorio entre 1 y 6
    int randomNumber = random(1, 7);
 
    // Ponemos los pines en estado correcto para mostrar el número randomNumber
    for (int e = 0; e < 8; e++)
    {
      digitalWrite(e + 3, numero[randomNumber][e]);
    }
 
    delay(500);
  }
}
```
¡Y ya está! Cómo ves el código es super sencillo, aunque como todo en programación hay infinitas maneras de hacerlo, está es una que funciona.

A continuación el código completo.
```swift
// Constantes pines
#define PULSADOR 2
 
// Array multidimensional para mostrar los números
byte  numero[10][8] =
{
  { 1, 1, 1, 1, 1, 1, 0, 0 }, // 0
  { 0, 1, 1, 0, 0, 0, 0, 0 }, // 1
  { 1, 1, 0, 1, 1, 0, 1, 0 }, // 2
  { 1, 1, 1, 1, 0, 0, 1, 0 }, // 3
  { 0, 1, 1, 0, 0, 1, 1, 0 }, // 4
  { 1, 0, 1, 1, 0, 1, 1, 0 }, // 5
  { 1, 0, 1, 1, 1, 1, 1, 0 }, // 6
  { 1, 1, 1, 0, 0, 0, 0, 0 }, // 7
  { 1, 1, 1, 1, 1, 1, 1, 0 }, // 8
  { 1, 1, 1, 0, 0, 1, 1, 0 } // 9
};
 
void setup() {
  // Iniciamos el monitor serie
  Serial.begin(9600);
 
  // Ponemos los pines de los segmentos en modo OUTPUT (salida)
  for (int i = 2; i < 10; i++)
  {
    pinMode(i, OUTPUT);
  }
 
  // Ponemos el pin del pulsador en modo INPUT (entradda)
  pinMode(PULSADOR, INPUT);
 
  //Establecemos la semilla fija
  randomSeed(analogRead(A0));
}
 
void loop() {
  // Leemos el valor del pulsador
  int valor = digitalRead(PULSADOR);
 
  // Si está pulsado
  if (valor == HIGH)
  {
 
    //Genera un numero aleatorio entre 1 y 6
    int randomNumber = random(1, 7);
 
    // Ponemos los pines en estado correcto para mostrar el número randomNumber
    for (int e = 0; e < 8; e++)
    {
      digitalWrite(e + 3, numero[randomNumber][e]);
    }
 
    delay(500);
  }
}
```
Una vez está el código escrito, Verificar/Compilar, si no tenemos errores, conectamos la placa al pc, y una vez que la detecte, subimos el código a está.


![](https://github.com/Elenadr/MyArduinoProjects/blob/main/DadoDigital/Captura%20de%20pantalla%202021-12-05%20a%20las%2013.36.52.png?raw=true)


Y ¡voilá! ¡¡Ya tenemos nuestro dado digital!!

# 5. Ejemplo de Funcionamiento
Aquí podemos ver cómo funciona. Si pulsamos el botón, cada vez muestra un numero distinto el display.

![](https://github.com/Elenadr/MyArduinoProjects/blob/main/DadoDigital/Funcionamiento.gif?raw=true)


# Autor
* [Elena María del Río](https://github.com/Elenadr)
# Páginas de interés
* [Programar fácil](https://programarfacil.com/categoria/blog/)
* [Display](https://www.electrontools.com/Home/WP/display-7-segmentos/)
* [Arduino](https://www.arduino.cc/)
# Licencia
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/80x15.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">licencia de Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional</a>.  

