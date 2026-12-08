# Algoritmos genéticos: resumen de conceptos teóricos

## 1. ¿Qué es un algoritmo genético?

Un **algoritmo genético (AG)** es una técnica de búsqueda y optimización inspirada en la evolución biológica y en la selección natural propuesta por Charles Darwin. Fue desarrollado por John H. Holland en los años setenta dentro de la computación evolutiva, una rama de la inteligencia artificial.

En la naturaleza, los seres vivos que están mejor adaptados a su entorno sobreviven con más facilidad, se reproducen y transmiten sus características a sus descendientes. Con el paso de las generaciones, la población completa se adapta mejor. Un algoritmo genético imita este mecanismo, pero en lugar de organismos vivos evoluciona **soluciones a un problema**.

### La idea central

En lugar de calcular directamente la mejor solución, el algoritmo:

1. **Genera muchas soluciones al azar.**
2. **Evalúa** qué tan buena es cada una.
3. Deja que **las mejores se reproduzcan** y combinen sus características.
4. Introduce **pequeños cambios aleatorios**.
5. **Repite** el proceso durante muchas generaciones.

Con cada vuelta, las soluciones tienden a mejorar.

### ¿Por qué usarlos?

Los AG son útiles cuando:

- El espacio de búsqueda es enorme y no se pueden probar todas las posibilidades.
- No existe una fórmula directa para resolver el problema, o esta es muy complicada.
- Se busca una **buena solución aproximada** en un tiempo razonable, aunque no siempre sea la óptima exacta.

Son algoritmos **estocásticos**: combinan **azar** (población inicial, cruces y mutaciones aleatorias) con **evaluación dirigida** (el fitness decide quién se reproduce). Por eso no son una búsqueda totalmente ciega ni totalmente determinista.

### Analogía biológica

| En la biología | En el algoritmo genético |
|---|---|
| Conjunto de organismos de una especie | Población de soluciones |
| Un organismo | Individuo / cromosoma |
| Un rasgo hereditario (por ejemplo, el color de ojos) | Gen |
| La versión concreta del rasgo (ojos verdes) | Alelo |
| Una generación de la especie | Una iteración del algoritmo |
| Adaptación al entorno | Fitness |
| Los más aptos sobreviven y se reproducen | Selección natural |
| Los hijos se parecen a sus padres | Herencia (cruce) |
| Mutaciones y recombinación genética | Variación |

---

## 2. Los conceptos clave

Para explicar cada concepto se usa el ejemplo del código de la tarea: encontrar **6 pesos** (w₁ … w₆) que, multiplicados por las entradas `[4, -2, 3.5, 5, -11, -4.7]` y sumados, den **44**.

### 2.1 Población

Es el **conjunto de soluciones candidatas que coexisten en una generación**.

**Por qué importa:** el tamaño de la población es un equilibrio. Si es pequeña, hay poca diversidad y el algoritmo puede estancarse pronto en una solución mediocre. Si es muy grande, explora más zonas del espacio de búsqueda, pero cada generación cuesta más tiempo porque hay que evaluar a más individuos.

**Población inicial:** normalmente se genera al azar dentro de un rango válido, para empezar con la mayor variedad posible.

*En el ejemplo:* la población tiene **10 individuos** (`sol_per_pop=10`), es decir, 10 vectores de pesos distintos que conviven al mismo tiempo.

### 2.2 Individuo / cromosoma

Es **una solución candidata completa**. Se le llama *individuo* porque es un miembro de la población y *cromosoma* porque, como en biología, reúne toda la información genética en una sola estructura, que normalmente es un vector.

**Codificación:** la forma de representar una solución depende del problema. Las más comunes son:

- **Binaria:** una cadena de 0 y 1 (por ejemplo, `10110`).
- **Números reales:** un vector de valores decimales, como en este ejemplo.
- **Permutaciones:** un orden de elementos, útil para rutas o calendarios.

*En el ejemplo:* un individuo es un vector de 6 números reales, por ejemplo `[0.6, 5.6, 2.8, 2.3, -2.4, -1.1]`.

### 2.3 Gen

Es **cada variable dentro del individuo**. Un cromosoma está formado por varios genes, y cada gen representa una parte de la solución. Los genes son las "piezas" que el cruce combina y que la mutación altera.

*En el ejemplo:* cada peso wᵢ es un gen. Como hay 6 pesos, cada individuo tiene **6 genes** (`num_genes=6`).

### 2.4 Alelo

Es **el valor concreto que toma un gen**. La diferencia con el gen es esta: el gen es la posición o variable (por ejemplo, "el peso w₁") y el alelo es el valor que ocupa esa posición en un individuo específico (por ejemplo, 2.3).

*En el ejemplo:* el gen w₁ puede tener el alelo 2.3 en un individuo y el alelo −1.7 en otro. En la población inicial, los alelos se generan al azar entre −2 y 5 (`init_range_low=-2`, `init_range_high=5`).

### 2.5 Generación

Es **una iteración completa del ciclo evolutivo**: se evalúa la población, se seleccionan padres, se cruzan, se mutan y se forma la población siguiente. Cada vez que el ciclo se completa, la población "avanza" una generación.

**Criterios de parada:** el algoritmo debe saber cuándo detenerse. Los más usados son:

- Llegar a un **número máximo de generaciones**.
- Alcanzar un **fitness suficientemente bueno**.
- Detectar que el fitness **ya no mejora** durante muchas generaciones.

*En el ejemplo:* el algoritmo corre **100 generaciones** (`num_generations=100`), y ese número funciona como criterio de parada.

### 2.6 Fitness / aptitud

Es **una medida numérica de qué tan buena es una solución**. Es el "criterio de supervivencia" del algoritmo: le dice al AG qué individuos son mejores y, por lo tanto, cuáles tienen más posibilidades de reproducirse. Un fitness alto significa una mejor solución.

**Es la pieza que se diseña para cada problema.** El resto del algoritmo (selección, cruce, mutación) es casi igual en cualquier problema, pero la función de fitness cambia según lo que se quiera optimizar. Una función mal diseñada puede llevar al algoritmo a resolver el problema equivocado.

*En el ejemplo:* se calcula la salida de la ecuación con los pesos del individuo, se mide qué tan lejos queda de 44 y se invierte ese error:

```
fitness = 1 / (|salida − 44| + 0.000001)
```

- El valor absoluto indica qué tan lejos queda de la meta, sin importar si se pasó o se quedó corto.
- Al invertir, un error pequeño produce un fitness grande.
- El 0.000001 evita dividir entre cero cuando la salida es exactamente 44; por eso el fitness máximo posible es 1,000,000.

### 2.7 Selección natural

Es el mecanismo por el cual **los individuos con mayor fitness tienen más probabilidad de reproducirse**. Es la presión que empuja a la población hacia mejores soluciones.

**Un equilibrio importante:** si se seleccionan solo a los mejores, el algoritmo avanza rápido pero la población se vuelve muy parecida y se pierde diversidad (convergencia prematura). Si se da demasiada oportunidad a los peores, el avance es lento. Los distintos métodos de selección manejan este equilibrio de formas diferentes:

| Método | Cómo funciona |
|---|---|
| Estado estable (`sss`) | Elige directamente a los mejores. Es rápido, pero puede perder diversidad. |
| Ruleta (`rws`) | La probabilidad de ser padre es proporcional al fitness; los mejores tienen más oportunidades, pero los demás también. |
| Torneo (`tournament`) | Varios individuos compiten al azar y gana el mejor del grupo. Ofrece buen equilibrio entre velocidad y diversidad. |
| Ranking (`rank`) | Se basa en la posición, no en el valor del fitness, para que un "superindividuo" no domine la población. |
| Aleatoria (`random`) | Elige al azar; se usa sobre todo para pruebas. |

**Elitismo y conservación de padres:** algunos AG conservan sin cambios a los mejores individuos de una generación para que no se pierdan por accidente al cruzar o mutar.

*En el ejemplo:* se usa `"sss"` con 4 padres por generación (`num_parents_mating=4`) y se conserva 1 padre sin cambios (`keep_parents=1`).

### 2.8 Herencia

Es el principio de que **los hijos reciben características de los padres**. En un AG, la herencia se implementa con el **cruce (crossover)**, que combina los genes de dos padres para crear hijos. Así se conservan y se recombinan las características que ya demostraron ser buenas, en lugar de partir de cero.

**Tipos de cruce más comunes:**

| Tipo | Descripción |
|---|---|
| Un punto (`single_point`) | Se elige un punto de corte; el hijo toma los genes anteriores al corte de un padre y los posteriores del otro. |
| Dos puntos (`two_points`) | Dos cortes; el hijo hereda el segmento central de un padre y los extremos del otro. Conserva mejor los bloques de genes que funcionan bien juntos. |
| Uniforme (`uniform`) | Para cada gen se decide al azar de qué padre se hereda. Mezcla más fina y diversa. |
| Disperso (`scattered`) | Similar al uniforme, con una máscara aleatoria que decide qué genes vienen de cada padre. |

### 2.9 Variación

Es lo que **introduce diversidad** en la población. Sin variación, el algoritmo solo podría mezclar lo que ya existe y se estancaría. Se logra con dos operadores:

- **Cruce:** al recombinar genes de padres distintos aparecen combinaciones nuevas.
- **Mutación:** cambia al azar algunos genes de un individuo. Permite descubrir valores que no existían en la población y evita que el algoritmo se quede atrapado en una solución mediocre (**óptimo local**).

**Un equilibrio delicado:** con muy poca mutación la población se estanca; con demasiada, el algoritmo se vuelve casi una búsqueda aleatoria y pierde lo que ya había aprendido.

*En el ejemplo:* se usa mutación aleatoria (`mutation_type="random"`) sobre el 15 % de los genes (`mutation_percent_genes=15`). Con 6 genes, esto equivale a mutar 1 gen por individuo.

---

## 3. El ciclo completo de un algoritmo genético

Todos los conceptos anteriores trabajan juntos en un ciclo que se repite hasta cumplir un criterio de parada:

1. **Inicialización:** se crea una población inicial de individuos con genes aleatorios.
2. **Evaluación:** se calcula el fitness de cada individuo.
3. **Selección:** se eligen como padres los individuos más aptos.
4. **Cruce y mutación:** los padres generan hijos (herencia) y se alteran algunos genes (variación).
5. **Reemplazo:** la nueva generación sustituye a la anterior.

Después se vuelve al paso 2 hasta llegar al número de generaciones definido o a una solución suficientemente buena.

### Pseudocódigo

```
crear población inicial al azar
repetir durante N generaciones:
    calcular el fitness de cada individuo
    seleccionar los mejores como padres
    generar hijos mediante cruce
    mutar algunos genes de los hijos
    formar la nueva población
devolver el mejor individuo encontrado
```

---

## 4. Un ejemplo paso a paso (con números ilustrativos)

Los siguientes números son inventados y solo sirven para entender cómo trabajan los operadores.

**Evaluación.** Con las entradas `[4, -2, 3.5, 5, -11, -4.7]`, el individuo `[1, 1, 1, 1, 1, 1]` produce:

```
salida = 4 − 2 + 3.5 + 5 − 11 − 4.7 = −5.2
error = |−5.2 − 44| = 49.2
fitness = 1 / 49.2 ≈ 0.020
```

Es un fitness muy bajo porque la salida está lejos de 44. En cambio, un individuo cuya salida fuera 44.0034 tendría un fitness de aproximadamente 297.

**Cruce de un punto.** Dos padres de 6 genes y un corte después del tercer gen:

```
Padre 1:  [ 2.3, -1.0,  4.1 |  0.5,  3.2, -0.7 ]
Padre 2:  [-1.5,  3.8,  0.2 |  2.9, -0.4,  4.6 ]
Hijo:     [ 2.3, -1.0,  4.1 |  2.9, -0.4,  4.6 ]
```

El hijo hereda los tres primeros genes del padre 1 y los tres últimos del padre 2.

**Mutación.** Se altera un gen del hijo al azar:

```
Antes:    [ 2.3, -1.0,  4.1,  2.9, -0.4,  4.6 ]
Después:  [ 2.3, -1.0,  4.1,  2.9,  1.7,  4.6 ]
```

El quinto gen cambió de −0.4 a 1.7. Si el nuevo individuo resulta mejor, tendrá más probabilidad de reproducirse en la siguiente generación.

---

## 5. Ventajas y limitaciones

**Ventajas**

- Funcionan en problemas donde no existe una fórmula directa de solución.
- No requieren conocer la "forma" matemática del problema, solo poder evaluar qué tan buena es una solución.
- Exploran muchas soluciones a la vez gracias a la población.
- Son flexibles: se adaptan a distintos tipos de problemas cambiando la codificación y el fitness.

**Limitaciones**

- No garantizan encontrar la solución óptima, solo una buena aproximación.
- Pueden estancarse en un óptimo local si la diversidad se pierde demasiado pronto.
- Requieren ajustar parámetros (tamaño de población, tasa de mutación, número de generaciones) y a veces hace falta probar varias configuraciones.
- Evaluar el fitness muchas veces puede ser costoso en problemas complejos.

**Aplicaciones típicas:** optimización de rutas y horarios, diseño de piezas y estructuras, ajuste de parámetros de modelos de aprendizaje automático, planificación de recursos y juegos.

---

## 6. Conclusión

Un algoritmo genético no resuelve el problema con una fórmula: **lo hace evolucionar**. La población aporta diversidad, el fitness define qué es mejor, la selección natural favorece a los más aptos, la herencia conserva lo bueno y la variación explora cosas nuevas. Repetido durante varias generaciones, este ciclo permite encontrar soluciones muy cercanas a la óptima, como en el ejemplo de los 6 pesos que producen una salida de 44.
