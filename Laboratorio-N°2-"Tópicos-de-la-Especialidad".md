# Informe Número 2
### Joaquín Aníbal González Bravo, Grupo 1
## Objetivos
* Objetivo General
    - Familiarizar al alumno con el uso del microcontrolador arduino.
* Objetivos Específicos
    - Reconocer todos los componentes necesarios.
    - Realizar las conexiones de los circuitos necesarios entre los elementos utilizados.
    - Comprobar procedimiento que realizan los códigos a ejecutar.
    - Comprender el funcionamiento de un LED.
## Elementos utilizados
* Arduino UNO
* LED
* Resistencia
* Cables
* Protoboard
## Método experimental
Inicialmente el profesor explica brevemente que acciones se llevarán a cabo en la experiencia. La mayoría del alumnado presente, no contaba con el programa "Arduino" en su computador, por lo cual el primer problema a resolver fue que todos contaran con este. Posterior a esto el profesor indica realizar la conexión de un PIN del microcontrolador pasando por una resistencia eléctrica y un LED en un protoboard, para finalmente re circular en la tierra (o como esta escrito en la placa "GND").
### Circuito N°1
Se realizan las conexiones mostradas en la Imagen N°1 (simulación realizada en TinkerCad), para posteriormente energizar el circuito conectando el Arduino al computador; después de comprobar que el microcontrolador esta recibiendo corriente eléctrica se procede a "verificar y "subir" un código de ejemplo, este energiza el LED a ensayar por 1000 mili segundos y lo desenergiza por el mismo intervalo de tiempo. En este punto el profesor explica cada una de las funciones y palabras claves que componen dicho código, finalmente se comprueba el correcto funcionamiento entre el código ejemplo y la ejecución realizada por el LED.

Circuito eléctrico:

![](https://github.com/fraonez/Laboratorio-2-Robotica/blob/master/Circuito.png) 

Circuito en TinkerCad:

![](https://github.com/fraonez/Laboratorio-2-Robotica/blob/master/ArduinoTinkercad.png)

Código utilizado: https://github.com/fraonez/joaquin/blob/master/Blink.ino
### Circuito N°2
Básicamente consiste en el mismo circuito anterior, la modificación que se realizó, es el código de programación, para este caso la tarea a realizar por el microcontrolador era recorrer un ciclo "for", el cual poseía un contador entre 1 y 10, logrando que el actuador se energizara y desenergizara 1 segundo, para en la segunda fase hacerlo por 2 segundos y de este modo llegar  hasta 10 segundos para repetir el ciclo.

Código utilizado: https://github.com/fraonez/joaquin/blob/master/2._For.ino
## ¿Que es un LED?
### Como funciona
"Las bases de la tecnología LED está bastada en el diodo, este es un componente electrónico de dos puntas que permite la circulación de energía a través de él en un solo sentido. Se trata del envío de energía a través de los materiales conductores.

Para crear el diodo LED, se unen dos regiones: N y P. En la juntura de las regiones se forma una barrera potencial cuya función es impedir el paso de los electrones de la región N a la P cuando no se encuentran debidamente polarizados y los electrones no poseen la suficiente energía para atravesarla.

Cuando le aplicamos tensión que permite polarizar directamente a los extremos de un LED, los electrones que provienen de la fuente de suministro de corriente directa comienzan a fluir. Cada vez que un electrón en exceso con carga negativa presente en la región N adquiere energía para poder vencer la resistencia que le ofrece la barrera de potencial, la atraviesa y se combina con un hueco positivo en exceso en la región P. En el mismo instante que ocurre esa combinación, la energía en exceso que adquirió el electrón para poder atravesar la barrera de potencial, se transforma en energía electromagnética, que se libera en forma de fotón de luz."
### Potencia de trabajo y resistencia
![](https://github.com/fraonez/Laboratorio-2-Robotica/blob/master/calcolo-resistenza-led-2.jpg)

## Conclusión
Se concluye el cumplimiento de los requerimientos u objetivos planteados inicialmente, cabe mencionar que las mayores dificultades del ensayo radicaron en ámbitos de programación y en el reconocimiento de los componentes. Fue posible realizar las conexiones necesarias para el circuito, así como también lograr incorporar el código realizado, en el arduino UNO. También se encontraron dificultades a la hora de desarrollar el repositorio en Github, puntualmente con subir archivos a la plataforma, pudiendo finalmente resolver estas dudas. Por ultimo, se entiende el procedimiento necesario para desarrollar tareas con el microcontrolador y llevarlas a cabo con un actuador, como lo fue el LED en este caso.

## Referencias
* https://www.tecnicasei.com/como-funciona-un-led/
* https://www.inventable.eu/2010/08/23/como-conectar-un-led/
