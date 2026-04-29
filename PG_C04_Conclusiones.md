## Conclusiones aplicaciones de identificación de defectos del grupo 1

En el análisis del proyecto yt-java-game mediante InCode se han identificado defectos relevantes como God Class en la clase Button y Camera, así como Data Class en clases como GameObject o Tile. La herramienta ha permitido detectar rápidamente estas anomalías, aunque ha sido necesario revisar manualmente el código para confirmar que realmente representan problemas de diseño y no decisiones intencionadas del desarrollador.

## Conclusiones aplicaciones de identificación de defectos del grupo 2

Las métricas utilizadas (WMC, LCOM, CBO, NP) han resultado útiles para identificar patrones problemáticos. Por ejemplo, valores altos de complejidad y baja cohesión han permitido justificar la presencia de God Class, mientras que el elevado número de parámetros en métodos como Button.Button(...) ha evidenciado defectos de tipo Data Clumps. Sin embargo, estas métricas no son concluyentes por sí solas y deben interpretarse en el contexto del sistema.

## Conclusiones aplicaciones de identificación de defectos del grupo 3

Durante el análisis se han detectado defectos como Feature Envy en métodos como saveMap(TileManager tm) o isInside(AABB p), donde se observa una fuerte dependencia de datos externos. Estos defectos requieren una interpretación manual, ya que la herramienta identifica el patrón pero no evalúa su impacto real en el diseño global del sistema.

## Conclusiones aplicaciones de identificación de defectos del grupo 4

Se ha observado que los defectos se concentran principalmente en ciertos paquetes como ui y states, donde se agrupan clases con responsabilidades diversas. Esto refuerza la idea de que el uso combinado de herramientas automáticas y análisis manual permite detectar tanto problemas locales (clases y métodos) como problemas estructurales (paquetes).




## Conclusión de general convergencia

En conjunto, el análisis realizado muestra que la detección de defectos de código en yt-java-game requiere la combinación de herramientas automáticas, métricas y revisión manual. Los resultados obtenidos coinciden en señalar problemas de cohesión, acoplamiento y distribución de responsabilidades. La convergencia de estos enfoques permite obtener una visión más completa de la calidad del sistema y de su facilidad de mantenimiento.