### ## Instituto Tecnológico de Costa Rica

### ## Ingeniería en Computadores

### ## Algoritmos y Estructuras de Datos 1

### ## Grupo 3

### ## Proyecto 1: Circuit Designer

### ## Profesor: Antonio González Torres

### ## Estudiante: Gretchell Ochoa Quintero 2016081584






























## # I.Introducción:

Esta documentación corresponde al primer proyecto del curso Algoritmos y Estructuras de Datos 1, impartido bajo al Área Académica de Ingeniería en Computadores del Instituto Tecnológico de Costa Rica. Este trabajo fue desarrollado bajo el lenguaje de programación de Java.
El objetivo a alcanzar es poder diseñar e implementar una aplicación que permita la edición de diagramas lógicos, que utilice estructuras de datos lineales vistas en clase, como por ejemplo, las listas enlazadas. Así también como investigar acerca del paradigma de programación orientada a objetos y aplicar patrones de diseño.


## # II.Breve descripción del problema: 

Circuit designer es una aplicación para editar diagramas lógicos, este viene con siete componentes básicos: and, nand, or, nor, not, xor, xnor. Los usuarios pueden arrastrar estos componentes e ir conectando compuertas. El programa se encarga de ver si estos diseños pueden ser posibles, viendo los resultados del circuito deseado en una tabla de verdad.


## # III.Planificacion y Administracion del Proyecto:

# Historias de usuario:
-Como usuario general puedo usar los siete componentes básicos que me ofrece la aplicación.
-Como usuario general puedo arrastrar y conectar cualquiera de los componentes con el fin de diseñar un circuito lógico.
-Como usuario general puedo escribir las entradas y las salidas de cada componente que se va a usar.
-Como usuario general puedo solicitar el resultado de la tabla de verdad del circuito que diseñe.


# Distribución de historias de usuario por criticalidad y secuencia de uso:
-Como usuario general puedo usar los siete componentes básicos que me ofrece la aplicación.
-Como usuario general puedo arrastrar y conectar cualquiera de los componentes con el fin de diseñar un circuito lógico.
-Como usuario general puedo solicitar el resultado de la tabla de verdad del circuito que diseñe.
-Como usuario general puedo escribir las entradas y las salidas de cada componente que se va a usar.


# ## Minimal System Span:

Los requerimientos que son escenciales de principio a fin son los siguientes:

-Escribir las entradas y las salidas para cada componente que quiera usarse.
-Arrastrar los componentes de la paleta al cuadro diseñado para conectarlos.
-Se tienen que ir guardando las opciones escogidas en listas. 
-Escribir los valores booleanos que se quieran para generar la tabla de verdad.
-Generar la tabla de verdad.


# Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental: 

Lo primero que se hizo fue leer el proyecto detenidamente para poder entenderlo, después de eso se subrayó en tres colores los sustantivos, adjetivos y verbos para facilitar la distribución de tareas. 
Después se hizo un diagrama de clases inicial donde se pudo ver que iba con que y que se conectaba con que. Con este diagrama se puede dividir el trabajo en pequeñas tareas para después juntarlo todo.
Según la prioridad de las user stories, desarrolle el código, por lo tanto empecé con las tareas más relevantes hasta que llegue a las que casi no se necesitaban.

# Descomposición de cada user stories en tareas:

-Hacer que aparezcan los siete componentes básicos que ofrece la aplicación en la interfaz.
-Hacer que se pueda arrastrar y conectar cualquiera de los componentes del circuito lógico.
-Hacer que el usuario escriba las entradas y las salidas de cada componente que se va a usar.
-Generar la tabla de verdad del circuito que el usuario diseño.



## IV.Diseño:


# Diagrama de clases :

![](https://github.com/g74253/Circuit-Design/blob/master/umlciruit.PNG?raw=true)

## V.Implementación: 

# Bibliotecas utilizadas: 
 Se utilizan las biblioteca AWT (Abstract Window Toolkit), Java Swing y Java util que contienen herramientas útiles para la interfaz gráfica del proyecto.

# Descripción detallada de los algoritmos desarrollados: 

En el programa se utilizaron diferentes tipos de ADT (Abstract data type), patrones de diseño y programación orientada a objetos. 

Se usaron listas para registrar las entradas, salidas y demás opciones que escogió el usuario para mantener un orden de operaciones y así facilitar el uso de la tabla de verdad.

Nodo:
Atributos: 
-Value
-Next Node

Métodos:
-Get
-Set

Listas:
Atributos:
-Head (First node)
-Largo de la lista

Métodos:
-add
-remove
-get
-size


# Display: 
Se muestra una paleta con los componentes básicos del sistema, debajo de estos hay un botón para generar la tabla de verdad. A la derecha de la paleta se encuentra el lugar donde pueden ser arrastrados los componentes y abajo de estos se encuentran las cajas de texto para colocar las entradas y salidas correspondientes.


# Problemas Encontrados:

-Si se arrastra y suelta un componente en la paleta, se sustituye el que estaba por el nuevo y no se puede volver a arreglar a menos que se ejecute de nuevo el programa.
-El programa puede funcionar sin que estén todas las entradas escritas.
-No se pudo implementar el botón de guardado al circuito.


# VI.Conclusión:

Se pudo lograr el objetivo principal del proyecto que fue implementar una aplicación que permite la edición de diagramas lógicos con el lenguaje de programación java, con el cual se pudo aplicar diferentes tipos de datos abstractos como listas y arreglos. 
Se pudo investigar acerca del paradigma orientado a objetos en java, para la implementación de clases, atributos y métodos. También se pudieron aplicar patrones de diseño para la solución del problema. 



# VII.Bibliografía:
https://www.codeproject.com/Questions/326416/write-code-for-XOR-NAND-NOR-XNOR-Logics
https://stackoverflow.com/questions/1090098/newline-in-jlabel
https://code.sololearn.com/cOz8B63zZavQ/#java
https://stackoverflow.com/questions/16683548/open-a-new-window-by-button-press
https://www.geeksforgeeks.org/java-swing-jtextfield/
https://www.javatpoint.com/java-mouselistener
https://docs.oracle.com/javase/tutorial/uiswing/events/mouselistener.html
https://stackoverflow.com/questions/2419555/how-to-obtain-mouse-click-coordinates-outside-my-window-in-java/6050894#6050894
http://1bestcsharp.blogspot.com/2015/02/java-how-to-drag-and-drop-image-in-java.html







