# Paquetes con defectos

## Paquete principal – game

El sistema tiene una estructura con 59 clases y un volumen considerable de métodos (410), lo que indica una complejidad moderada del sistema.

A partir del análisis con InCode, podemos ver que los defectos se distribuyen entre varias clases del sistema, destacando especialmente aquellas relacionadas con la gestión de entidades, renderizado y control del juego.

La distribución de defectos sugiere la existencia de acoplamiento entre componentes y posibles problemas de cohesión, especialmente en las clases más centrales del sistema.

## Clases con defectos

### Button – alta concentración de defectos

La clase Button presenta la mayor severidad acumulada (21), lo que indica que contiene múltiples defectos detectados por InCode. Esto sugiere una posible acumulación de responsabilidades o problemas de diseño interno.

### Camera – posible mala distribución de responsabilidades

La clase Camera presenta una severidad acumulada elevada (14), lo que indica la posible presencia de defectos relacionados con acoplamiento o uso excesivo de datos externos.

### Entity y GameObject – diseño base con problemas

Las clases Entity y GameObject, que actúan como base para otras entidades del sistema, presentan defectos detectados. Esto es especialmente relevante, ya que los problemas en clases base pueden propagarse al resto del sistema.

### MenuState – lógica de control

La clase MenuState presenta defectos asociados a la gestión de estados del sistema, lo que puede indicar problemas en la separación de responsabilidades entre lógica de control y representación.

### Clases adicionales

Otras clases como HoleBlock, Save, SpriteSheet, TileManager y TileMapObj también presentan defectos, aunque con menor severidad, lo que indica que los problemas están distribuidos a lo largo del sistema.

## Métodos con defectos

### Data Clumps

Se detectan 7 instancias de Data Clumps, lo que indica la repetición de grupos de parámetros en distintos métodos. Este defecto sugiere que ciertos datos deberían agruparse en estructuras más cohesivas.

### Feature Envy

Se identifican 2 casos de Feature Envy, donde métodos acceden más a datos de otras clases que a los propios. Esto indica una posible mala asignación de responsabilidades entre clases.

### External Duplication

Se detectan 2 casos de duplicación externa, lo que indica la existencia de código similar en distintas clases. Esto dificulta el mantenimiento y aumenta el riesgo de inconsistencias.

### Defectos de diseño a nivel de clase

El análisis también identifica defectos estructurales relevantes:

Data Class (5 instancias)
Indica la existencia de clases con datos pero poca lógica, lo que sugiere un diseño poco orientado a objetos.
God Class (3 instancias)
Señala clases con demasiadas responsabilidades, dificultando su mantenimiento.
Tradition Breaker (2 instancias)
Indica posibles problemas en la jerarquía de herencia y uso inadecuado de clases base.