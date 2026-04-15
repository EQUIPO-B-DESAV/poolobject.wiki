# Conclusiones intervalos de medidas y valores anómalos jMonkeyEngine
Se trata de un proyecto enorme, de 1,7 millones de líneas de código. El TLLOC por paquete tiene mucha disparidad, lo cual indica modularización desigual.

A nivel de método, tiene una complejidad McCabe muy buena (con valores muy bajos, 1-2). Esto quiere decir que los métodos son muy simples. Esta impresión se ve reforzada por el TLOC de 3-10 líneas por método.

A nivel de clase, nos encontramos con clases de unas 309 líneas cada una (TLOC), con una cantidad de entre 3-18 métodos por cada una (WMC). Vemos una herencia poco profunda (DIT 0-2), y sin clases hijas (NOC 0). El acoplamiento es moderado-alto (CBO 2-12), sin acoplamiento in/out aparente (CBOI 0). El número de métodos potencialmente ejecutado es de 3-28 (RFC), lo cual suena muy vasto y variable. Finalmente, podemos ver rangos muy amplios en los NM / NPM / NLM / NLPM, lo cual indica un diseño muy heterogéneo, con clases de tamaños muy dispares, lo cual se ve corroborado con el TLLOC por clase de 16-102.

En conclusión, parece que jMonkeyEngine tiene clases que pueden llegar a ser muy grandes, pero siempre muy acopladas, y además internamente bien estructuradas, con métodos pequeños y simples y herencia contenida.

# Conclusiones intervalos de medidas y valores anómalos Java Snake

Es el proyecto más corto de los tres. El TLLOC por paquete no presenta gran disparidad, lo cual indica una modularización bastante uniforme y sencilla.

A nivel de método, tiene una complejidad McCabe muy baja, lo que indica que los métodos son bastante simples. Además el TLOC de aproximadamente 3-7 líneas por método, lo cual refleja una implementación clara, con responsabilidades muy acotadas y fácil de mantener.

A nivel de clase, nos encontramos con clases de tamaño reducido, con un TLOC aproximado de 2-5 líneas por clase, y una cantidad de entre 2-5 métodos por cada una (WMC). Hay una herencia prácticamente inexistente (DIT 0-1), y sin clases hijas (NOC 0). El acoplamiento es bajo (CBO 1-2), sin acoplamiento in/out apreciable (CBOI 0). El número de métodos potencialmente ejecutados es bajo (RFC 2-6), lo cual indica que las clases tienen responsabilidades limitadas y bien definidas. Además, los rangos de NM / NPM / NLM / NLPM y atributos son muy reducidos y homogéneos, lo que refleja un diseño consistente entre clases.

En conclusión, el proyecto Snake presenta clases pequeñas, poco acopladas y con métodos muy simples, lo que facilita su comprensión y mantenimiento. No se observan valores anómalos ni clases excesivamente complejas, aunque el diseño es bastante básico y con escaso uso de herencia o estructuras más avanzadas.

# Conclusiones intervalos de medidas y valores anómalos Shattered Pixel Dungeon

Se trata de un proyecto de tamaño medio, con unas 126 mil líneas de código en total. El TLLOC por paquete presenta una variabilidad contenida, situándose entre 35 y 62, lo cual indica una modularización bastante equilibrada.

A nivel de método, encontramos una complejidad McCabe baja, con valores de 1 a 3, y métodos cortos de 4 a 11 líneas. Esto sugiere que el comportamiento lógico de cada método es directo, fácil de seguir y de mantener.

A nivel de clase, nos encontramos con componentes de un tamaño moderado de entre 12 y 69 líneas lógicas, pero con una cantidad considerable de métodos, ya que el WMC va de 4 a 21 y el número de métodos totales llega a rangos altos de 14 a 82. Vemos un uso marcado de la herencia, con un DIT de 3 a 4, algo muy propio de la arquitectura de un juego roguelike donde los objetos, armas y personajes suelen compartir jerarquías profundas. El acoplamiento es moderado, con un CBO de 4 a 14, y los valores de LCOM5 entre 1 y 3 indican que algunas clases podrían tener una falta de cohesión, aglutinando responsabilidades diversas y variables.

En conclusión, Shattered Pixel Dungeon muestra una arquitectura clásica de videojuegos complejos, fuertemente apoyada en la herencia y con clases que actúan como gestores o entidades con muchos métodos pequeños, manteniendo un buen nivel de legibilidad interna a pesar del inevitable acoplamiento entre los sistemas del juego.

# Conclusión de general convergencia

Tras analizar las métricas de los tres proyectos podemos observar que los resultados a gran escala varían drásticamente dependiendo del tamaño y la naturaleza del software. Al comparar un motor gráfico masivo como jMonkeyEngine con un proyecto básico como Snake o un juego de tamaño medio como Shattered Pixel Dungeon, resulta evidente que las líneas de código totales, el tamaño de los paquetes o la cantidad de clases no convergen en absoluto. La arquitectura que demanda cada tipo de problema es única, lo que provoca que métricas estructurales como el nivel de acoplamiento o la profundidad del árbol de herencia sean muy dispares entre un repositorio y otro.

A pesar de estas grandes diferencias arquitectónicas, sí encontramos una clara convergencia cuando analizamos el código a su nivel más bajo. En los tres casos estudiados vemos que la complejidad ciclomática de los métodos se mantiene siempre en valores mínimos y que la cantidad de líneas por método es muy reducida. Esto nos demuestra que, sin importar el dominio del problema a resolver o lo complejo que deba ser el diseño general de clases, los desarrolladores tienden a aplicar el mismo principio básico de mantener la lógica interna lo más simple posible, asegurando así que el código sea fácil de leer, probar y mantener a lo largo del tiempo.

* **¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**

Al analizar los proyectos seleccionados se observa que los estadísticos del primer y tercer cuartil no convergen de manera absoluta en su volumen total. Esto ocurre porque cada proyecto tiene una escala y naturaleza muy distintas, abarcando desde un motor gráfico gigante hasta un juego básico. A pesar de esto, sí existe una clara convergencia en las métricas de diseño a bajo nivel, como la complejidad ciclomática de los métodos y su longitud, donde todos tienden a mantener valores muy bajos para asegurar la legibilidad. Ocurre exactamente lo mismo con la media aritmética y la mediana, ya que no convergen globalmente en la cantidad de líneas totales pero sí muestran la misma tendencia arquitectónica hacia métodos pequeños y controlados.

* **¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**

Sobre la posibilidad de realizar una evaluación automatizada a través de estos valores estadísticos, la respuesta es afirmativa pero con ciertos matices. Estos estadísticos permiten configurar herramientas de calidad que detecten desviaciones o valores anómalos de forma automática, levantando alertas cuando una clase supera el umbral esperado de complejidad o acoplamiento. No obstante, esta evaluación automatizada sirve únicamente como una guía y no puede sustituir el criterio analítico del desarrollador, ya que un valor atípico puede estar perfectamente justificado por las necesidades puntuales del dominio del problema.

* **¿Los valores de las métricas pueden depender de los tipos de software?**

Los valores de las métricas dependen fuertemente del tipo de software que se está desarrollando. Un motor de videojuegos requiere estructuras lógicas masivas, lo que influye en sus altos niveles de métodos por clase y en su acoplamiento. Por otro lado, un juego de rol de exploración de mazmorras basará sus métricas en niveles de herencia más profundos para clasificar sus entidades, mientras que un juego lineal clásico mantendrá estructuras muy planas. Esto confirma que la naturaleza del problema dicta en gran medida la topología del código resultante y sus métricas asociadas.

* **¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**

El proceso de trabajo influye de forma directa en la calidad del producto que reflejan estas métricas. Las prácticas metódicas de desarrollo y las revisiones constantes tienden a reducir la complejidad de las clases de forma natural. Por ello, resultaría sumamente interesante añadir métricas de proceso al estudio para tener una visión más completa. Algunas métricas útiles serían la frecuencia de confirmaciones en el repositorio, la cantidad de desarrolladores modificando un mismo archivo de forma simultánea o el tiempo medio de resolución de incidencias. Estas medidas ayudarían a entender cómo madura el proyecto y si la forma de trabajar del equipo propicia una deuda técnica manejable.