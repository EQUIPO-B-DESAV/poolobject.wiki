# Conclusiones intervalos de medidas y valores anómalos jMonkeyEngine
Se trata de un proyecto enorme, de 1,7 millones de líneas de código. El TLLOC por paquete tiene mucha disparidad, lo cual indica modularización desigual.

A nivel de método, tiene una complejidad McCabe muy buena (con valores muy bajos, 1-2). Esto quiere decir que los métodos son muy simples. Esta impresión se ve reforzada por el TLOC de 3-10 líneas por método.

A nivel de clase, nos encontramos con clases de unas 309 líneas cada una (TLOC), con una cantidad de entre 3-18 métodos por cada una (WMC). Vemos una herencia poco profunda (DIT 0-2), y sin clases hijas (NOC 0). El acoplamiento es moderado-alto (CBO 2-12), sin acoplamiento in/out aparente (CBOI 0). El número de métodos potencialmente ejecutado es de 3-28 (RFC), lo cual suena muy vasto y variable. Finalmente, podemos ver rangos muy amplios en los NM / NPM / NLM / NLPM, lo cual indica un diseño muy heterogéneo, con clases de tamaños muy dispares, lo cual se ve corroborado con el TLLOC por clase de 16-102.

En conclusión, parece que jMonkeyEngine tiene clases que pueden llegar a ser muy grandes, pero siempre muy acopladas, y además internamente bien estructuradas, con métodos pequeños y simples y herencia contenida.

# Conclusiones intervalos de medidas y valores anómalos 2

# Conclusiones intervalos de medidas y valores anómalos 3

# Conclusión de general convergencia

* **¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**

* **¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**

* **¿Los valores de las métricas pueden depender de los tipos de software?**

* **¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**
