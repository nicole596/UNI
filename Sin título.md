Guion del Bloque 2: Fundamento teórico del algoritmo de Prim
Grupo 4 · Algoritmo de Prim (Árboles de Expansión Mínima) · Integrante 2 · Tiempo asignado: 7 minutos
Cómo usar este guion
Cada diapositiva dura unos 50 segundos. El texto está escrito para hablarlo, no para leerlo: memoriza la idea de cada párrafo y usa la diapositiva como guía. Las reglas de la exposición son tres: no leer código, no usar la pizarra y citar siempre el contenido de la presentación. Por eso cada diapositiva indica qué señalar en pantalla y qué fuente va en el pie.
Vocabulario común del equipo: conjunto visitado, cola de prioridad y arista candidata.
Diapositiva
Tema
Tiempo
Entrada
Transición desde el integrante 1
5 s
1
La propiedad del corte
50 s
2
Mecánica del algoritmo
50 s
3
Grafo de prueba
40 s
4
Iteraciones 1 y 2
50 s
5
Iteración 3: el empate
50 s
6
Iteraciones 4 y 5
50 s
7
Iteraciones 6 y 7
50 s
8
Resultado
40 s
Salida
Transición al integrante 3
10 s
Total aproximado: 6 minutos y 25 segundos, lo que deja unos 35 segundos de margen para pausas. Si te pasas de tiempo, recorta la diapositiva 3.
Entrada (5 s)
El integrante 1 te pasa la palabra con: "Para entender cómo Prim resuelve esto sin probar todas las combinaciones, pasamos a su fundamento."
"Gracias. Voy a explicar cómo funciona Prim: primero la idea y luego una ejecución completa."
Diapositiva 1: La propiedad del corte (50 s)
En pantalla: el grafo dividido por una línea roja entre visitados y no visitados, con la arista D-E en naranja.
Señalar: la línea roja y la arista naranja.
Pie de diapositiva: Cormen et al. (2009), cap. 23, teorema del corte (Theorem 23.1).
Guion:
"Todo el algoritmo descansa en una sola idea, que es la que vemos en esta diapositiva. Imaginen que dividimos los vértices en dos grupos: los visitados, a la izquierda de la línea roja, y los no visitados, a la derecha.
Varias aristas cruzan esa línea: C-E con peso 7, D-F con peso 8 y D-E con peso 4, que es la que está en naranja. La más barata, D-E, es una arista segura, y segura significa que podemos agregarla sin miedo, porque existe un árbol de expansión mínimo que la contiene. Esta propiedad es el teorema del corte que presentan Cormen y colaboradores.
Prim aplica esta regla una y otra vez, y así va haciendo crecer un único árbol."
Diapositiva 2: Mecánica del algoritmo (50 s)
En pantalla: cuatro tarjetas numeradas con los pasos del algoritmo.
Señalar: la tarjeta 4, que es el paso clave.
Pie de diapositiva: Cormen et al. (2009), cap. 23, "Prim's algorithm", p. 634; Sedgewick y Wayne (2011), sec. 4.3.
Guion:
"Esto se traduce en cuatro pasos, que ven en las tarjetas. Primero, marcamos un vértice inicial como visitado. Segundo, metemos sus aristas en una cola de prioridad. Tercero, sacamos la arista más barata de la cola.
El cuarto paso es el más importante. Si esa arista lleva a un vértice nuevo, lo agregamos al árbol y metemos sus aristas en la cola. Si no, la descartamos, porque es una arista obsoleta.
Repetimos hasta tener V menos 1 aristas. Recuerden estos tres elementos: conjunto visitado, cola de prioridad y aristas candidatas, porque mis compañeros los usarán en sus bloques."
Si añades el pseudocódigo: fusiónalo con esta diapositiva y explica cuatro zonas, sin leer línea por línea: la preparación, la extracción de la mínima, el descarte de obsoletas y el ingreso de nuevas candidatas. Aclara que es la variante perezosa (lazy Prim), equivalente a la de Cormen que usa claves. Pie: "Adaptado de Sedgewick y Wayne (2011), sec. 4.3".
Diapositiva 3: El grafo de prueba (40 s)
En pantalla: el grafo de 8 vértices (A a H) y 13 aristas.
Señalar: las dos aristas de peso 4 (A-B y D-E) y las dos de peso 5 (B-D y F-H).
Pie de diapositiva: Elaboración propia.
Guion:
"Para ver todo esto en acción, usaremos este grafo, que será el mismo para todo el equipo. Tiene 8 vértices y 13 aristas.
Lo elegimos porque no es trivial. Fíjense en el grafo: A-B y D-E pesan 4, y eso crea un empate. B-D y F-H pesan 5, son baratas, pero no se eligen. Además, esto genera entradas obsoletas en la cola, que veremos enseguida.
Partimos desde el vértice A."
Diapositiva 4: Iteraciones 1 y 2 (50 s)
En pantalla: dos grafos, con su línea de cola debajo de cada uno.
Señalar: la arista naranja y la línea de cola de cada grafo.
Pie de diapositiva: Elaboración propia, variante lazy Prim (Sedgewick y Wayne, 2011).
Guion:
"A la izquierda tenemos la primera iteración. Solo A está visitado, y en la línea de cola vemos dos candidatas: A-B con 4 y A-C con 2. Sale A-C, la naranja, y el acumulado es 2.
A la derecha, la segunda iteración. Ya entró C, así que se sumaron sus aristas a la cola. Ahora la mínima es C-D con peso 3, que sale. El acumulado pasa a 5.
Noten que el corte cambió: ahora los visitados son A, C y D."
Diapositiva 5: Iteración 3, el empate (50 s)
En pantalla: un grafo y su cola, con A-B y D-E en las primeras posiciones.
Señalar: las dos primeras entradas de la cola.
Pie de diapositiva: Elaboración propia.
Guion:
"Aquí aparece el empate. En la línea de cola, A-B y D-E pesan 4 las dos. Nuestra regla es elegir la arista cuyo vértice visitado aparece antes en el alfabeto, así que sale A-B.
El orden de desempate no cambia el peso total, solo el orden en que se construye el árbol. Las dos aristas eran seguras.
Y fíjense en algo importante: al entrar B, no se agrega ninguna arista nueva a la cola, porque B-C y B-D ya llevan a vértices visitados. El acumulado es 9."
Diapositiva 6: Iteraciones 4 y 5 (50 s)
En pantalla: dos grafos con su cola; en la cola aparecen entradas marcadas como obsoletas.
Señalar: las entradas B-D y B-C marcadas como obsoletas.
Pie de diapositiva: Elaboración propia.
Guion:
"Ahora sale D-E, con acumulado 13, y después E-F, con acumulado 15.
Miren la línea de cola en esta diapositiva. B-D y B-C aparecen marcadas como obsoletas. Son aristas baratas, de 5 y de 6, pero sus dos extremos ya están dentro del árbol. Si las eligiéramos, formaríamos un ciclo.
Por eso el paso 4 del algoritmo es tan importante: la cola las sigue entregando, y cada vez las descartamos."
Diapositiva 7: Iteraciones 6 y 7 (50 s)
En pantalla: dos grafos con su cola, con el acumulado en 18 y en 22.
Señalar: F-G, G-H y F-H en la línea de cola.
Pie de diapositiva: Elaboración propia.
Guion:
"En la iteración 6 entra G por la arista F-G, de peso 3, y el acumulado sube a 18.
En la 7, la última, sale G-H con peso 4. Es interesante porque F-H, con 5, también llegaba a H, pero G-H es más barata. La cola ofrece las dos, y gana la mínima.
Con esto llegamos a 7 aristas, que es exactamente V menos 1, y el algoritmo termina."
Diapositiva 8: Resultado (40 s)
En pantalla: el grafo final con las 7 aristas verdes y el número grande 22.
Señalar: el número 22 y las aristas verdes.
Pie de diapositiva: Elaboración propia; garantía de optimalidad: Cormen et al. (2009).
Guion:
"Este es el árbol final. El número grande de la derecha, 22, es el peso total, y es la suma de las aristas verdes que vemos en el grafo.
La razón de que sea el mínimo es la que vimos al inicio: cada vez que sacamos una arista, era la más barata del corte en ese momento. Esa es la garantía de Prim.
Este resultado, peso 22 con estas 7 aristas, es el que mi compañero del bloque 4 reproducirá en C++."
Salida (10 s)
"Ya sabemos que el algoritmo funciona. Ahora el integrante 3 nos explicará cuánto cuesta en tiempo y memoria."
Datos de respaldo por si hay preguntas
• Qué es una arista segura: una arista que se puede agregar al árbol parcial sin impedir que se complete hasta un árbol de expansión mínimo. Si hay empate en el corte, todas las empatadas son seguras.
• Por qué hay entradas obsoletas: la variante perezosa guarda aristas en la cola y no actualiza prioridades, porque std::priority_queue no lo permite. Las obsoletas se descartan al sacarlas.
• Tamaño máximo de la cola en la traza: 7 entradas, en la iteración 6.
• Resultado esperado: peso 22 con las aristas A-C, C-D, A-B, D-E, E-F, F-G y G-H.
• Fuerza bruta en este grafo: C(13, 7) = 1716 subconjuntos de aristas, dato del bloque 1.
Consejos para ensayar
• Mueve el cursor hacia el elemento antes de nombrarlo, para que el público mire donde tú quieres.
• Cita elementos concretos (el color, el número, la posición) en vez de decir solo "en la diapositiva".
• Alterna las fórmulas: "como vemos en...", "fíjense en la arista naranja...", "en la línea de cola de abajo...", "en el paso 4 del esquema...".
• No repitas el texto de la diapositiva palabra por palabra, porque se parece a leer.
• Ensaya con cronómetro. Si superas los 7 minutos, recorta primero la diapositiva 3.
Referencias
Verifica edición, capítulo y teorema en tu ejemplar antes de presentar.
1.  Cormen, T. H., Leiserson, C. E., Rivest, R. L., y Stein, C. (2009). Introduction to algorithms (3.ª ed.). MIT Press.
2.  Sedgewick, R., y Wayne, K. (2011). Algorithms (4.ª ed.). Addison-Wesley.
3.  Prim, R. C. (1957). Shortest connection networks and some generalizations. Bell System Technical Journal, 36(6), 1389-1401. (Solo si mencionas la historia.)
4.  Jarník, V. (1930). O jistém problému minimálním. Práce Moravské Přírodovědecké Společnosti, 6, 57-63. (Solo si mencionas la historia.)
5.  Dijkstra, E. W. (1959). A note on two problems in connexion with graphs. Numerische Mathematik, 1, 269-271. (Solo si mencionas la historia.)
Elaboración propia: el grafo de prueba, la traza, las imágenes y los guiones.