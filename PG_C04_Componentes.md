### Paquetes con defectos

### Paquete principal – game

Este paquete concentra la mayor parte de la lógica del juego, incluyendo la gestión del bucle principal, actualización de entidades y renderizado. Esta concentración de responsabilidades sugiere un diseño con baja cohesión y alto acoplamiento, ya que diferentes funcionalidades del sistema están agrupadas en un mismo módulo.

Además, la presencia de múltiples responsabilidades dentro del mismo paquete dificulta la mantenibilidad del sistema, ya que cualquier cambio en una parte del juego puede afectar a otras funcionalidades relacionadas.

### Clases con defectos

### Game.java – posible God Class

La clase Game actúa como núcleo del sistema, encargándose del control del bucle principal, actualización del estado del juego y renderizado. Esta acumulación de responsabilidades indica una posible violación del principio de responsabilidad única, característica típica de una God Class.

Este diseño puede dificultar la extensibilidad y reutilización del código, ya que cualquier modificación en la lógica del juego puede requerir cambios en esta clase central.

### Handler.java – mezcla de responsabilidades

La clase Handler gestiona colecciones de objetos del juego y su actualización, lo que puede indicar una mezcla de responsabilidades entre almacenamiento, lógica de negocio y control de flujo.

Este tipo de diseño puede derivar en problemas de mantenimiento, especialmente si la clase continúa creciendo en complejidad.

### Clases de entidades (por ejemplo Player.java, Enemy.java) – posible duplicación

Las clases que representan entidades del juego comparten estructuras y comportamientos similares. Esto puede dar lugar a duplicación de código si no se reutilizan correctamente mediante herencia o composición.

La duplicación aumenta el coste de mantenimiento, ya que cualquier cambio debe replicarse en múltiples clases.

### Métodos con defectos

### Métodos de actualización (tick()) – posible Feature Envy

Algunos métodos de actualización acceden intensivamente a datos de otras clases (como el Handler o el estado global del juego), lo que sugiere una posible presencia de Feature Envy, donde un método depende más de otras clases que de la suya propia.

### Métodos de renderizado (render()) – alta complejidad

Los métodos encargados del renderizado pueden contener múltiples condiciones y operaciones gráficas, lo que incrementa su complejidad ciclomática. Esto dificulta su comprensión y mantenimiento.

### Métodos con parámetros repetidos – Data Clumps

Se observa la posible repetición de grupos de parámetros relacionados (por ejemplo coordenadas, dimensiones o estados), lo que puede indicar la presencia de Data Clumps.

Este defecto sugiere que dichos parámetros deberían agruparse en una estructura común para mejorar la claridad y reutilización del código.