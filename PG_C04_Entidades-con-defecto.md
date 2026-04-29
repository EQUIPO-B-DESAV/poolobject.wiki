En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utiliza principalmente la herramienta InCode, junto con inspecciones manuales del código.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Paquete con alta concentración de defectos | Subsistema | ui | - | Alta severidad acumulada (Button = 21) | InCode |
| Paquete con mezcla de responsabilidades | Subsistema | states | - | Múltiples clases de control de estado | InCode |
                         
### Clases con defectos

*Defectos dentro de clases- Complejidad innecesaria*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| God Class | Clase | ui.Button | - | WMC alto, baja cohesión y alta severidad acumulada (21) | InCode |
| God Class | Clase | Camera | - | WMC alto, baja cohesión y alta severidad acumulada (14) | InCode |



*Defectos dentro de clases -  Duplicación*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| External Duplication | Clase | Entity | - | Código duplicado entre clases, LC/VG | InCode |
| External Duplication | Clase | GameObject | - | Código duplicado entre clases, LC/VG | InCode |


*Defectos dentro de clases -  Lógica condicional*

No aparece ningún defecto de ese grupo.

*Defectos entre clases - Datos*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Data Class | Clase | GameObject | - | WMC bajo, LCOM alto, NOA | InCode |
| Data Class | Clase | TileManager | - | WMC bajo, LCOM alto, NOA | InCode |
| Data Class | Clase | Tile | - | WMC bajo, LCOM alto, NOA | InCode |
| Data Class | Clase | TileMapObj | - | WMC bajo, LCOM alto, NOA | InCode |
| Data Clumps | Método | Button.Button(...) | - | NP alto (muchos parámetros) | InCode |
| Data Clumps | Método | drawArray(...) | - | NP alto (parámetros repetidos) | InCode |


*Defectos entre clases – Herencia*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Tradition Breaker | Clase | states.MenuState | - | DIT, NOC, ruptura en la jerarquía de herencia | InCode |
| Tradition Breaker | Clase | Gathers | - | DIT, NOC, ruptura en la jerarquía de herencia | InCode |


*Defectos entre clases – Responsabilidad*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Feature Envy | Método | saveMap(TileManager tm) | - | CBO alto, LCOM bajo | InCode |
| Feature Envy | Método | isInside(AABB p) | - | CBO alto, LCOM bajo | InCode |


*Defectos entre clases- Adecuación al cambio*

No aparece ningún defecto de ese grupo.

*Defectos entre clases- Biblioteca de clases*

No aparece ningún defecto de ese grupo.

### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Data Clumps | Método | Button.Button(...) | - | NP alto (muchos parámetros) | InCode |
| Data Clumps | Método | drawArray(...) | - | NP alto (parámetros repetidos) | InCode |
| Feature Envy | Método | saveMap(TileManager tm) | - | CBO alto, LCOM bajo | InCode |
| Feature Envy | Método | isInside(AABB p) | - | CBO alto, LCOM bajo | InCode |
