# Guía de estudio — Final de Análisis Matemático (IAM)

Qué estudiar, qué ejercicios de las prácticas hacer y en qué orden resolver los finales,
según lo que realmente se toma.

- **Fecha:** a confirmar. Los llamados de fin de año fueron el 2/12/2013, 6/12/2016,
  28/11/2017 y 17/12/2024; los de febrero, el 12 y el 18/2/2025; los de julio, entre el 10
  y el 27.
- **Entra todo el programa:** prácticas 1 a 8, incluida `4) Suseciones.pdf`, que en la
  cursada no entró en ningún parcial (solo en la tarea de la unidad 8). En el final **siempre**
  hay dos límites de sucesiones.
- **Ahora sí se puede usar todo:** L'Hôpital, derivadas y asíntotas oblicuas valen en
  cualquier ejercicio. L'Hôpital es para funciones: en sucesiones se usa D'Alembert, Cauchy,
  "cero por acotada" o la propiedad $a_n = f(n)$ (diapositiva 21).

---

## El patrón del final

Desde 2017 todos los finales presenciales tienen **5 ejercicios de 20 puntos, siempre los mismos cinco
temas y en el mismo orden** (en 2019 la nota fue sobre 100: 53,25 puntos dieron un 5).
Desde 2022 la consigna está en voseo ("Calculá", "Decidí"); antes, en usted, pero es el mismo examen.

| #   | Tema                                                                                                                                                  | Práctica      |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| 1   | (a) Dominio de una función con raíces, logaritmos y exponenciales · (b) asíntotas horizontales o verticales                                          | 1, 2, 3, 5, 8 |
| 2   | Recta tangente o normal "a ciegas": te dan la tangente de $f$ y piden la de $f(x^2+2x)$, $x \cdot f(2x-4)$, $f(x)/x$... o un parámetro $k$ | 7             |
| 3   | Cuatro límites: **(a) y (b) de sucesiones**, (c) y (d) de funciones (indeterminaciones que salen con L'Hôpital)                                      | 4, 5, 8       |
| 4   | Te dan **solo $f'$**: crecimiento, extremos, concavidad (la $f''$ la calculás vos), gráfico con datos extra, imagen o cantidad de soluciones de $f(x)=k$ | 8             |
| 5   | Optimización con el lado restringido a un intervalo cerrado (comparar con los bordes)                                                                 | 8             |

Lo que más se repite, casi textual:

- **Ej. 3 c):** el límite de abajo salió en 2015, 2017, 2023 y febrero 2025 (con $x$ o
  $x^3$ adelante del logaritmo).

  $$\lim_{x \to 1} \frac{x\ln(x) + 1 - x}{x^2 - 2x + 1}$$

- **Ej. 3 a):** potencia contra factorial ($3^{2n+1}/n!$, $5^{3n+1}/n!$, $(5n+1)/(n+2)!$) →
  D'Alembert. Raíz enésima de una suma de exponenciales → Cauchy o sacar factor común.
- **Ej. 3 b):** algo con $\operatorname{sen}(n)$, $\cos(n)$ o $(-1)^n$ → cero por acotada.
- **Ej. 3 d):** $\infty \cdot 0$ y potencias $0^0$ / $\infty^0$: $x\,e^{5x-1}$ en $-\infty$,
  $\sqrt[3]{x^2}\ln(x)$ en $0^+$, $(x^2+1)^{4/x}$ y $(x^2+5)^{1/x}$ en $+\infty$.
- **Ej. 5:** caja de base cuadrada (2013, 2015, 2016, 2018, 2019, 2023 y 2024), triángulo
  rectángulo de hipotenusa 100 con base entre 80 y 90 (los dos llamados de febrero 2025),
  rectángulo o corral con el lado acotado.

### Dónde se pierden puntos (marcas de los docentes)

- **Límites con exponente variable** ($\infty^0$, $0^0$, $1^\infty$): M o R en 2016, 2018,
  2019 y 2022. Hay que escribir $e^{\ln(\cdot)}$, pasar el límite al exponente y nombrar la
  propiedad.
- **Cero por acotada mal justificada** en sucesiones con $\cos(n)$ o $(-1)^n$: R en 2018 y
  M en 2022.
- **Derivadas con parámetro $k$** ("valores de $k$ para que haya un mínimo en 0"): 0/10
  en 2019, R en 2016 y 2018. Hay que revisar cada $k$ por separado y descartar con
  argumento.
- **Optimización:** R, M o 0 en 2013, 2016, 2018 y 2019. Casi siempre por no escribir la
  función con su dominio o por no comparar con los bordes del intervalo.

### Variantes de los finales viejos (2013–2016, 6 ejercicios)

Mismos temas, más sueltos. Lo que agregan:

- Intervalos de continuidad y conjunto de negatividad $\{x \in \operatorname{Dom}(f) : f(x) < 0\}$.
- "¿Se puede definir $f$ fuera del dominio para que sea continua?" (discontinuidad evitable).
- Valores de $k$ para que $(0, 8)$ sea mínimo local o $(0, 3)$ sea punto de inflexión.
- Valores de $k$ para que $y = 2x + 1$ sea asíntota oblicua.
- **Estudio completo desde la fórmula** (sin $f'$ dada) y "sin calcular $f''$, decidí si hay
  puntos de inflexión" (se deduce del gráfico).
- Derivabilidad por definición ($3\sqrt[3]{x} - x + 2$ en 0, en 2013).

---

## Qué estudiar de cada práctica

`[ ]` = mínimo. **(clave)** = calcado de ejercicios de final.

### Prácticas 1, 2 y 3 — Dominio (ejercicio 1 a)

Solo lo que hace falta para calcular dominios con raíces, logaritmos, exponenciales y
módulos, y resolver las inecuaciones que salen.

- [ ] **P1 – 3** (a, d, e, f) — dominio natural.
- [ ] **P2 – 5** (d, e, f, h) y **12** (a, b, c) — inecuaciones con módulo y dominio con
      módulo en el denominador. **(clave)** para los de 2013 y 2014.
- [ ] **P3 – 14** (todos) — inecuaciones exponenciales y logarítmicas, incluida la base $1/3$.
      **(clave)**
- [ ] **P3 – 15** a y **16** a — dominio con $\ln(x^2-5x+6)$, $\ln(2^x-3)$, $\ln(x+1)$ en
      el denominador. **(clave)**

Material: `teoria/Material de lectura/definiciones y propiedades practica 3.pdf`
(monotonía de $a^x$ y $\log_a$: si la base es menor que 1, la desigualdad se da vuelta).

### Práctica 4 — Sucesiones (ejercicio 3 a y b)

Es lo único nuevo para el final. Diapositivas `21`, `22` y `23-Limite de sucesiones`.

- [ ] **6** (b, f, h, k, l, m, ñ) — álgebra de límites, potencias y "dividir por el que manda".
- [ ] **7** (a, b, d) — cero por acotada. **(clave)**
- [ ] **7** (e, g, h, i) — raíz enésima. **(clave)**
- [ ] **9** (b, c, d, f) — límites $1^\infty$ con el número $e$. **(clave)**
- [ ] **10** (todos) — D'Alembert y Cauchy con $n!$, $3^n$, $n^2$. **(clave)**
- [ ] **11** (a, b, c) — sándwich.

Si sobra tiempo: 5, 8, 13, 15. Se pueden saltear: 1, 2, 3, 4, 12, 14, 16 a 19
(recurrentes y subsucesiones no salieron nunca en un final).

### Práctica 5 — Límites y asíntotas (ejercicio 1 b y 3 c, d)

- [ ] **6** (g, h) — $\sqrt{x^2-3x} \pm x$ en $\pm\infty$: es el truco de la asíntota
      horizontal de 2023 y 2024. **(clave)**
- [ ] **7** (b, e, h) — límites laterales → asíntotas verticales. **(clave)**
- [ ] **9** (b, c, i, j, k) — límites con exponenciales y logaritmos.
- [ ] **11** (b, c, e) — cero por acotada en funciones.
- [ ] **13** (b, d, f, i) — $1^\infty$ en funciones.
- [ ] **15** (a, b, d, f, h) — mezcla; varios salen más fácil con L'Hôpital.

Material: `Limites-Trucos.md` y `Formulario.md`.

### Prácticas 6, 7 y 8 — Continuidad, derivadas y aplicaciones (ejercicios 2, 4 y 5)

Seguir los mínimos de [guia-2do-parcial.md](guia-2do-parcial.md). Para el final pesan más:

- P7: **13**, **25 a 27** (tangente de una composición conociendo la de $f$) y **18 a 20**
  (tangente con parámetro). **(clave)**
- P8: **6, 7, 8** (L'Hôpital), **16** (asíntotas), **19 y 21** (imagen y análisis a partir
  de $f'$), **23** (extremos en un intervalo cerrado) y **25 a 31** (optimización). **(clave)**

En la P6 alcanza con 5 y 12: Bolzano no salió en ningún final de la carpeta.

---

## Finales para resolver

Las consignas están en `Finales - IAM/para resolver/`. Lo que vayas resolviendo va en
`Finales - IAM/resueltos/`. Las resoluciones de otros están en `Finales - IAM/otros/`,
así no las ves sin querer.

Los archivos `... - consigna.pdf` son la primera página de un final resuelto, separada para
hacerlo sin ver la resolución (traen las marcas B / R / M del docente). Las fotos `.jpg`
son solo la consigna; algunas tienen correcciones encima.

### Prioridad alta — formato actual (2022–2025), del más difícil al más fácil

- [ ] **1. `2024-12-17 Final.jpeg`** — el más difícil. Dominio con
      $\sqrt{x^2+3} - 2x$ y $\ln(20-x)$ y asíntota horizontal (solo en $-\infty$: el dominio termina en 20),
      tangente paralela a $y = 11x$ conociendo solo $k'(x) = 2^{x^2}$, sucesión con
      $(-1)^n$, $\sqrt[3]{x^2}\ln(x)$ en $0^+$, $f'(x) = \ln(x^2 - 2x + 1)$ con un punto
      no derivable y "¿para qué $k$ la ecuación $f(x) = k$ tiene una sola solución?", y el
      esqueleto de una caja con varillas (sin intervalo: el dominio sale del problema).
      Trae marcas de una alumna.
- [ ] **2. `2025-02-18 Final.jpeg`** — dominio con $\ln(5-x) - \ln(3)$, normal y tangente de
      $f(x^2+2x)$, $n^3/3^{2n+1}$, raíz enésima de $(3 \cdot 2^n + 2 \cdot 3^n)/(n^2+n+1)$,
      el límite estrella de arriba, $x\operatorname{sen}(\pi + 4/x)$, estudio a partir de
      $f' = e^{5/x}(1 - 50/x^2 - 5/x)$ con asíntota oblicua (dos gráficos) y triángulo de
      hipotenusa 100 con **perímetro** máximo.
- [ ] **3. `2022-07-11 Final - consigna.pdf`** — dominio y asíntotas verticales de
      $(\sqrt{x+5}-2)/((x+1)\ln(8-x))$, tangente de $(f(x)-x)^3 + k^2x + k$ con $k$
      (paralela y dada), $3^{2n+1}/n!$, $(5 + (-1)^n)(\sqrt[n]{3n+1} - 1)$,
      $(x^2+1)^{4/x}$, estudio desde $f'$ con imagen, rectángulo de área 400 con perímetro
      mínimo. Resolución (nota 8, con M en los dos límites difíciles):
      `../otros/2022-07-11 Final RESUELTO (nota 8).pdf`.
- [ ] **4. `2025-02-12 Final.jpeg`** — dominio con $\sqrt{2-x}$ y $e^{x^2+2x-6} - e^9$,
      normal y tangente de $f(2x)$, $5^{3n+1}/n!$, $(5n + \operatorname{sen}(n))/(7n+5)$,
      $(x\cos x - \operatorname{sen} x)/(x \operatorname{sen} x)$, $(4x+1)e^{3x-1}$ en
      $-\infty$, $f' = \ln(x^2+3) - \ln(x^2+x+2)$ y triángulo de hipotenusa 100 con **área**
      máxima.

### Prioridad media — misma plantilla, 2017–2019

- [ ] **5. `2019-07-15 Final.pdf`** — el más difícil de esta tanda: "¿se puede definir
      $f(0)$ para que sea continua?", $((3n^2+n)/(3n^2+1))^{7n+\cos(n)}$,
      $x\ln(x^2+4x)$ en $0^+$, valores de $k$ para un mínimo local en 0 de un polinomio con
      $\sqrt{x^2+1}$, estudio desde $f'$ y cantidad de ceros, caja con tapa de plástico.
      Corregido (53,25/100, nota 5): mirá dónde perdió los puntos.
- [ ] **6. `2018-07-10 Final - consigna.pdf`** — dominio y tangente, $k$ para un punto
      crítico y un extremo en 0, $n + 2^n - 5^n$, $\sqrt{n^4+n^3} - n^2$, estudio desde
      $f' = (512 - 64x)/x^3$ con imagen dada, corral con alambre y el lado acotado.
      Resoluciones: `../otros/2018-07-10 Final RESUELTO (nota 8).pdf` y
      `../otros/2018-07-10 Final RESUELTO otro alumno (nota 7).pdf` (el corral quedó en 0
      y en R).
- [ ] **7. `2018-07-25 Final.pdf`** — asíntotas verticales, normal de $f$ y tangente de
      $x^2 f(x)$, $(\sqrt[3]{n} + \cos(n) + 4)/(\sqrt{n}+1)$, $(x^2+5)^{1/x}$, estudio de
      $(4 + 2/x)e^x$ desde la fórmula (dos gráficos, inflexión sin $f''$) y caja de
      8000 cm³ con base entre 12 y 16. Corregido (nota 6), con R y M marcados.
- [ ] **8. `2017-11-28 Final - consigna.jpg`** — dominio y extensión continua, normal con
      $k$, $(n^2 + 5^{3n+1})/2^{5n+1}$, un $1^\infty$, estudio desde $f'$ con
      "$f(x) = 4$ tiene una sola solución", triángulo bajo la parábola con área máxima y
      mínima. Resolución parcial: `../otros/2017-11-28 Final resuelto/`.
- [ ] **9. `2017-07-26 Final.jpg`** — dominio con $8^x$, tangente de
      $(f(x)-x)^2 + k^2x + k$ con $k$, $x\ln(x^2+x)$ en $0^+$, estudio de
      $(2x+2)e^{1-x^2/4}$ sin $f''$ y corral de 40000 m² con perímetro máximo **y** mínimo.
- [ ] **10. `2018-02-21 Final.jpg`** — dominio y asíntotas verticales, normal de $f$ y
      tangente de $f(x^2+1)$, $((n+2)/(n+1))^{2^n}$, raíz enésima, $\sqrt{n^2+5n+1} - n$,
      $(1-\cos(\pi x))/(x^2-4x+4)$, estudio de $(2x+1)e^{1-x^2}$ y caja con dos costos.
- [ ] **11. `2017-07-10 Final - consigna.pdf`** — dominio con $\sqrt{27 - 9^x}$ y
      $\log_{1/3}$, tangente con $k$, el límite estrella con $x^3\ln x$, estudio desde $f'$
      y el libro con márgenes. Resolución (nota 9, todo B):
      `../otros/2017-07-10 Final RESUELTO (nota 9).pdf`.

### Prioridad baja — formato viejo (2013–2016, 5 o 6 ejercicios)

Sirven para practicar las variantes de arriba ($k$ con extremos o inflexión, asíntota oblicua
con $k$, estudio desde la fórmula).

- [ ] **12. `2016-07-13 Final.jpg`** — $k$ para un punto de inflexión, estudio de
      $(x^2+2x-2)e^{-x}$ con imagen, alambre cortado en cuadrado y rectángulo (máximo y
      mínimo). Corregido (nota 4).
- [ ] **13. `2016-07-27 Final - consigna.pdf`** — tangente de $x \cdot f(2x-4)$,
      $(\cos(\pi x))^{1/(x^2-4)}$, $k$ para un mínimo local, $5\ln(x^2+9) - x$ e inflexión sin
      $f''$, tanque con radio entre 4 y 6. Resolución (nota 8):
      `../otros/2016-07-27 Final RESUELTO (nota 8).pdf`.
- [ ] **14. `2016-12-06 Final - consigna.pdf`** — puntos donde la tangente es
      $y = -x - 1$, $\operatorname{sen}(\pi x)/(x^3+x+2)$, estudio desde $f'$ y caja con
      material máximo y mínimo. Resolución (nota 7):
      `../otros/2016-12-06 Final RESUELTO (nota 7).pdf`.
- [ ] **15. `2016-10-03 Final.jpg`** — tangente con $a$, $k$ para que $y = 2x+1$ sea
      asíntota oblicua, $(2x-1)e^{2x+2}$ con "$f(x) = k$ tiene 2 soluciones", rectángulo de
      área 100 con diagonal mínima.
- [ ] **16. `2016-05-11 Final.jpg`** — normal con $a$, seis límites, $(2x+2)e^{1-x^2/4}$,
      caja recortando las esquinas de un cartón.
- [ ] **17. `2015-12-16 Final - consigna.pdf`** — tangente paralela y normal de $8/x$, caja
      sin tapa con superficie acotada (material máximo y mínimo). Resolución (nota 9):
      `../otros/2015-12-16 Final RESUELTO (nota 9).pdf`.
- [ ] **18. `2015-03-02 Final.jpg`** — clasificar discontinuidades y conjunto de
      negatividad, tangente con $k$, seis límites, $e^{2x - x^2/2}$ y rectángulo bajo
      $\sqrt{9-x}$.
- [ ] **19. `2014-07-14 Final.pdf`** — consigna copiada a mano: normal de $\sqrt{f(x)+5}$,
      seis límites, estudio con $f'$ y $f''$ dadas.
- [ ] **20. `2013-12-02 Final - consigna.pdf`** — continuidad y negatividad con módulo y
      $\log_3$, tangente de $\sqrt{f(x)}$, derivabilidad de $3\sqrt[3]{x} - x + 2$ en 0
      por definición, caja sin tapa con costo. Resolución (nota 10):
      `../otros/2013-12-02 Final RESUELTO (nota 10).pdf`.

### Simulacro

- [ ] **21. `2023-07-19 Final - consigna.pdf`** — hacelo con reloj la última semana: es del
      formato actual y de dificultad media. Dominio y asíntota horizontal en $-\infty$ de
      $(2x - \sqrt{x^2-100})/(x-20)$, tangente de $f(x)/x$ y de $f(x^2+x)$, raíz enésima,
      $(5n+1)/(n+2)!$, $x\,e^{5x-1}$ en $-\infty$, el límite estrella, estudio desde
      $f' = (x^2-2x)e^x$ con imagen, caja sin tapa con presupuesto de 300 y base entre 5 y
      15. Resolución de una alumna (nota 8) para corregirte:
      `../otros/2023-07-19 Final RESUELTO (nota 8).pdf`.

### Reserva (en `Finales - IAM/otros/`)

- `rejunte ejercicios de finales.pdf` y `rejunte 2 de ejercicios de final.pdf`: ~95 páginas
  de ejercicios de final resueltos en tableta, uno por página y con la consigna arriba. Son
  de un alumno, sin corrección: sirven para comparar, no como referencia de método.
- `virtual - *.pdf` (2020–2021): finales por campus de opción múltiple que dependen del
  DNI. Otro formato; sirven solo para practicar positividad y sucesiones con cotas.
- `2017-12-11 Final corto (Snell).docx`: un final corto atípico (ley de Snell con
  optimización).
- `2011 parciales y final TN resueltos.pdf`: programa viejo.

---

## Videos de sucesiones

Están en español y ordenados como la práctica 4. Se verificó que existen, con su título y
su canal (diciembre 2026), pero no se revisaron paso por paso contra el método de la
cátedra.

- **Usá la notación de la cátedra:** "cero por acotada", "límite generalizado de potencias"
  y los criterios de Cauchy y D'Alembert de la diapositiva 22.
- **Videos de España:** los de lasmatematicas.es, Matemático Compulsivo y Casa Hipatia
  resuelven los $1^\infty$ con la fórmula $e^{\lim b_n (a_n - 1)}$. En el final, llevá el
  límite a la forma $(1 + 1/x)^x$, como en la práctica 4, ejercicio 9.
- **Sucesiones, no series:** muchos videos de "D'Alembert" son de **series**, que no entran.
  Los de abajo son de límites de sucesiones.
- **Cómo verlos:** pausá en el enunciado, resolvelo y después compará.

⭐ = si hay poco tiempo, mirá solo estos.

| Tema | Video | Canal | Para qué sirve |
| --- | --- | --- | --- |
| Base | [Sucesiones: propiedades de los límites](https://www.youtube.com/watch?v=LRPCX-eJ4n8) | Pizarrón Verde | Álgebra de límites y "dividir por el que manda" (P4, ej. 6). |
| Cero por acotada | ⭐ [Sucesiones: propiedad cero por acotado](https://www.youtube.com/watch?v=DueQs259_Oc) | Pizarrón Verde | El ejercicio 3 b) del final, con $\operatorname{sen}(n)$, $\cos(n)$ o $(-1)^n$ (P4, ej. 7). |
| Cero por acotada | [Límite de sucesiones: propiedad "cero por acotada"](https://www.youtube.com/watch?v=n7mPcl3QaRo) | Carlos Fuentes | Tres ejemplos más, con el mismo nombre que usa la cátedra. |
| Sándwich | [Sucesiones: propiedad del sándwich](https://www.youtube.com/watch?v=_47Y_ZD4g4I) | Pizarrón Verde | P4, ej. 11. |
| Sándwich | [Límite de sucesiones con el teorema del sándwich](https://www.youtube.com/watch?v=qGdPuIR9hHk) | Pablo Borsoi - Mate Tutoriales | Un ejercicio de guía resuelto. |
| Cauchy y D'Alembert | ⭐ [Criterios de Cauchy y de D'Alembert (1 de 3)](https://www.youtube.com/watch?v=eWj4OEKCui8), [(2 de 3)](https://www.youtube.com/watch?v=NeY22d8QDtc) y [(3 de 3)](https://www.youtube.com/watch?v=RqvqYi4eQdI) | Pizarrón Verde | Teoría y ejemplos, para la potencia contra el factorial del ejercicio 3 a) (P4, ej. 10). |
| Cauchy y D'Alembert | [30 - Criterio de Cauchy](https://www.youtube.com/watch?v=lhITjuIyTKM) y [31 - Criterio de D'Alambert](https://www.youtube.com/watch?v=qiKnq5QZfGg) | Mate & CBC | Clases cortas del CBC, una por criterio. |
| Cauchy y D'Alembert | ⭐ [5 ejercicios de límites aplicando D'Alambert y Cauchy (parte 1)](https://www.youtube.com/watch?v=ezcJBF2hKQ0) | Mate & CBC | Práctica pura, con la raíz enésima de $n!$. |
| Raíz enésima | [Límite de sucesiones: teorema de Cauchy](https://www.youtube.com/watch?v=MI5K4fj7tx0) | Tu Matematica | Raíces enésimas como las de los finales de 2018, 2023 y 2025 (P4, ej. 7 e–i). |
| Raíz enésima | [La raíz enésima de c (demostración)](https://www.youtube.com/watch?v=kHS4ueLKLH0) | mate A | Por qué $\sqrt[n]{c} \to 1$, que se usa en todos los de arriba. |
| Número e | ⭐ [Límites: uno elevado a infinito con la definición del número e](https://www.youtube.com/watch?v=hEGEVrKMVXk) | Casa Hipatia | $1^\infty$ armando $(1 + 1/x)^x$, que es el método de la cátedra (P4, ej. 9). |
| Número e | [Número e, indeterminación 1 elevado a infinito](https://www.youtube.com/watch?v=JVG4Yi6u8Rc) | lasmatematicas.es | Más ejercicios; usa la fórmula atajo. |
| Diferencia de raíces | [Ejercicio 01. Radicales](https://www.youtube.com/watch?v=fm5ANvsJceU) y [Ejercicio 03. Radicales](https://www.youtube.com/watch?v=JhFpTmYzGUs) | Matemático Compulsivo | $\sqrt{n^2+5n+1} - n$ con el conjugado (P4, ej. 6 g y h; finales de 2016 y 2018). |
| Monótonas | [26 - Límites y teorema de sucesiones monótonas](https://www.youtube.com/watch?v=8l_nuaYKHiY) | Mate & CBC | Opcional: nunca salió en un final. |
| Simulacro | [Práctica 3: Sucesiones (lista)](https://www.youtube.com/playlist?list=PLTFGa_OpvT12YuHr83vQiKbTS7CQoHMQM) y [ejercicio de sucesiones de un primer parcial](https://www.youtube.com/watch?v=X354JIBGBbo) | Flor Cutraro | Ejercicios de parcial de Análisis 66 (CBC), del mismo nivel. |
| Repaso | [Guía 7: todo sobre sucesiones y series (clase en vivo)](https://www.youtube.com/watch?v=uDMdQdPYc1c) | NO ENTIENDO NADA | Clase larga de UBA XXI; saltá la parte de series. |

---

## Orden sugerido

1. **Práctica 4 (sucesiones)**, mínimos completos, con los ⭐ de los videos: es lo único
   que no llevás de los parciales y son 10 de los 100 puntos en todos los finales.
2. **Dominio y asíntotas:** P3 14–16, P2 12 y P5 6–7. Después hacé solo el ejercicio 1 de
   los finales 1 a 11 de corrido.
3. **Límites de funciones con L'Hôpital y exponente variable:** P8 6–8 y P5 13. Después,
   solo el ejercicio 3 de los finales 1 a 11 (son 44 límites).
4. **Repaso de P7 y P8** con [guia-2do-parcial.md](guia-2do-parcial.md): tangentes a ciegas,
   estudio desde $f'$ y optimización con bordes.
5. **Finales 1 a 11 completos**, en orden: arrancan por los más difíciles, así lo que
   queda al final se siente fácil.
6. **Final 21 como simulacro** con reloj, y corregilo con la resolución.
7. Finales 12 a 20 si sobra tiempo o para practicar un tema puntual.
