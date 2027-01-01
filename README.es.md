<p align="right"><a href="README.md">한국어</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a> · <a href="README.fr.md">Français</a> · <b>Español</b></p>

# 🔍 Upscaly: ampliador de imágenes que aspira a no perder información (무손실 지향 확대기) `v1.4.3`

Upscaly es una herramienta de ampliación de imágenes que aspira a no perder información. Funciona con un solo archivo (`upscaler.html`) y realiza todos los cálculos dentro del navegador.
No hay nada que instalar ni ningún sitio al que subir nada. Los pesos que usa la restauración aprendida (학습 복원) también van dentro de este archivo. La imagen nunca sale del dispositivo.

Versión actual **v1.4.3** · los cambios figuran en [12. Registro de cambios](#12-registro-de-cambios). El código fuente de desarrollo, las pruebas y el material de investigación están en el repositorio [Upscaly-dev](https://github.com/Velvitty/Upscaly-dev).

**Índice**

1. [Introducción sencilla](#1-introducción-sencilla)
2. [Principios](#2-principios)
3. [Funcionamiento](#3-funcionamiento)
4. [Algoritmos y fórmulas](#4-algoritmos-y-fórmulas)
5. [El mundo físico](#5-el-mundo-físico)
6. [Arquitectura](#6-arquitectura)
7. [Problemas y soluciones](#7-problemas-y-soluciones)
8. [Optimización](#8-optimización)
9. [Verificación](#9-verificación)
10. [Puntos fuertes](#10-puntos-fuertes)
11. [Limitaciones](#11-limitaciones)
12. [Registro de cambios](#12-registro-de-cambios)
13. [Referencias](#13-referencias)

---

## 1. Introducción sencilla

### Qué es esta herramienta

Al agrandar una imagen pequeña, lo habitual es que se vuelva borrosa, que aparezcan escalones o que surja un borde blanco alrededor de los contornos. Upscaly amplía cada tipo de imagen —fotografía, ilustración, cómic, documento, logotipo, pixel art— con el método adecuado para ella, reduciendo estos defectos y conservando al máximo la información que contenía la imagen original.

«Aspirar a no perder información» significa que la restauración se ajusta para que, al reducir la imagen ampliada de nuevo a su tamaño original, coincida con el original. La ampliación no inventa imagen que no estuviera en el original; se concentra en desplegar de la forma más verosímil la información que el original contiene. Las correcciones que se añaden encima, como el realce de contornos o la eliminación de escalones, son etapas que pulen esta restauración para que resulte agradable a la vista; al activarlas, el resultado se aparta un poco de la información original ([2.1](#21-ampliar-no-crea-información)).

### Ventajas

- **No hay nada que instalar.** Basta con abrir un único archivo en el navegador. Ni siquiera hace falta conexión a internet.
- **La imagen no sale del dispositivo.** No se usa ningún servidor ni ninguna biblioteca externa. Los pesos que aprendió la restauración aprendida y el núcleo WebAssembly también van dentro del archivo, y durante la ejecución no se conecta a ningún sitio. La única excepción es la tipografía de la interfaz; si no se puede descargar, se usa la del sistema.
- **Se ajusta por sí sola.** El botón 「Automático」(자동) identifica el tipo de imagen entre 9 clases y fija los ajustes midiendo directamente sobre esa imagen. En las clases y factores (2, 3, 4, 6 y 8×) confirmados por medición elige la restauración aprendida.
- **Aguanta ampliaciones grandes.** La imagen se calcula por teselas y cada fila de teselas se comprime y se encadena, de modo que, aunque el resultado tenga cientos de millones de píxeles, nunca se carga en memoria el resultado completo sin comprimir. Eso sí, el archivo PNG comprimido se acumula en memoria hasta que termina el guardado.
- **Degradados sin bandas.** Al guardar en 8 bits se mezcla un tramado fino para que no aparezcan bandas escalonadas en cielos y degradados ampliados. También se puede guardar en PNG de 16 bits.
- **Los colores de las fotos de móvil, tal cual.** Las fotos Display P3 de iPhone y otros dispositivos se leen en P3 y se guardan en P3, para que los rojos y verdes intensos no se apaguen.
- **Restauración de textura (opcional).** Se puede volver a añadir una textura fina a piel o tejidos que, al ampliarlos mucho, han quedado lisos como cera. Está desactivada por defecto.
- **Las imágenes transparentes también quedan limpias.** El color no se corre en los bordes semitransparentes.
- **Amplía con lo aprendido (restauración aprendida).** Una pequeña red convolucional, entrenada con pares de imagen reducida y original, decide los píxeles nuevos. Se acerca especialmente al original en imágenes de formas nítidas, como texto, líneas, logotipos y cómic. Para los archivos JPEG se usan aparte unos pesos que aprendieron también los artefactos de compresión. En los 62 fragmentos de validación quedó por encima del 「Automático」 de la versión anterior (v1.3.1) en +5.75 dB con entrada limpia a 2× y en +2.53 dB con entrada JPEG a 4× ([9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)). No inventa caras ni letras que no existen: lo que no se puede saber lo rellena con el promedio más verosímil.
- **También recupera las imágenes ya ampliadas (restauración de originales blandos).** Una imagen que ya se ha ampliado una vez, o que está empastada, sigue borrosa si se amplía tal cual. Si primero se reduce al tamaño que realmente contiene y después se vuelve a ampliar con la restauración aprendida, queda nítida. A 2×, 「Automático」 mide la imagen y la activa por sí mismo.
- **Dos objetivos: precisión y percepción.** Por defecto, 「Precisión」(정확도) amplía lo más cerca posible del original. 「Percepción」(체감) vuelve los contornos más pronunciados y hace aflorar el contraste enterrado, para que la imagen se vea más nítida. No aparecen bordes blancos (halos).

### Modo de uso

1. Abra `upscaler.html` en un navegador actual.
2. Pulse **Abrir imagen** (이미지 열기), arrastre la imagen a la pantalla o péguela. Se pueden abrir hasta 20 imágenes a la vez, en JPEG, PNG, WebP o AVIF.
3. Elija el **factor** (배율). Puede basarse en la longitud de ancho y alto (1–12×) o en el número de píxeles (superficie); si elige 「Automático」, se selecciona el mayor factor (3–8×) que este dispositivo puede procesar hasta el final.
4. Pulse **「Automático: (recomendado)」(자동: (권장, 추천))**. Mide el tipo y el estado de la imagen, rellena todos los ajustes de abajo y anota brevemente en qué se ha basado. Si la clase y el factor están confirmados por medición, fija la restauración aprendida y añade al final de la nota 「La elección final es la restauración aprendida (…)」(최종 선택은 학습 복원(…)). Si verse nítido importa más que ser fiel al original, elija 「Percepción」 en **Objetivo** (목표). Si en 「Percepción」 se elige la restauración aprendida, la intensidad de percepción puede quedar ajustada a 0 % o a 50 %. Es la intensidad más votada en la evaluación ([9.15](#915-evaluación-perceptiva)); si no le convence, súbala usted mismo.
5. Pulse **Ejecutar ampliación** (확대 실행). Si **Comparar con el original** (원본 비교) está activado, la mitad izquierda de la pantalla muestra el original ampliado por la aplicación con una B-spline cúbica, y la mitad derecha el resultado. La vista se desplaza arrastrando y se amplía con la rueda; están los botones **Ajustar** (맞춤, tecla F), **1:1** y **Comparar con el original** (tecla C).
6. **Guardar PNG** (PNG 저장) guarda la imagen actual y **Guardar todo** (모두 저장) guarda de una vez todas las imágenes procesadas.

### Si elige los ajustes usted mismo

Los paneles de la izquierda de la pantalla (debajo en pantallas estrechas) están dispuestos en el orden de procesamiento.

| Panel | Qué hace |
|---|---|
| Factor (배율) | Cuántas veces ampliar. 1× solo limpia, sin ampliar |
| Preajuste · automático (프리셋 · 자동) | 34 preajustes o 「Automático」 |
| Objetivo (목표) | 「Precisión」 (lo más cerca del original, por defecto) o 「Percepción」 (sube la pendiente de los contornos y el contraste local para verse más nítido, intensidad 0–150 %; 0 % no añade nada). Los preajustes y 「Automático」 no cambian el objetivo. 「Automático」 solo ajusta la intensidad al resultado de la evaluación cuando ha elegido la restauración aprendida en 「Percepción」 |
| Restauración de originales blandos (무른 원본 되살리기) | Reduce primero una imagen ya ampliada o empastada al tamaño que realmente contiene (⅔ · ½ · ⅓ · ¼) y después la restaura con la restauración aprendida. Se fija para cada imagen por separado y por defecto está desactivada. A 2×, 「Automático」 mide la imagen y la activa |
| Núcleo de reconstrucción (재구성 커널) | Cómo rellenar los píxeles nuevos (DCCI, restauración aprendida, pixel art, Lanczos, Catmull-Rom, Mitchell, vecino más próximo), ampliación por etapas, bloqueo del ringing, consistencia con el original. Al elegir 「Restauración aprendida · red neuronal pequeña (base 2, 3 y 4×)」(학습 복원 · 작은 신경망 (2·3·4배 기준)) aparecen debajo 「Modelo de restauración aprendida」(학습 복원 모델) (en esta versión solo va incluido 「General (todas las imágenes)」(일반 (모든 그림))) y 「Promedio de orientaciones」(방향 평균) (1, 4 u 8 orientaciones; por defecto, 8), y la ampliación por etapas no se usa a la vez |
| Limpieza de ruido y manchas (노이즈·잡티 정리) | Elimina el ruido y los artefactos JPEG antes de ampliar |
| Recuperación de nitidez (선명도 복원) | Deshace antes de ampliar el desenfoque producido al fotografiar o escanear |
| Eliminación de escalones (계단 제거) | Elimina los escalones promediando solo en la dirección del contorno, redibujado de contornos, suavizado de bloques JPEG |
| Realce de contornos (윤곽 강조) | Máscara de enfoque con supresión de halos |
| Restauración de textura (질감 되살리기) | Añade una textura fina que no estaba en el original. Desactivada por defecto; se recomienda 20–30 % para fotos y pintura |
| Procesamiento del color (색 처리) | Balance de blancos (función aparte que ni los preajustes ni el modo automático tocan), cálculo en luz lineal, tramado de 8 bits, guardado en 16 bits |

Las casillas y los controles deslizantes funcionan exactamente como se eligen. Por ejemplo, 「Ampliar por etapas」(단계로 나눠 확대), si se activa, divide la ampliación aunque según la medición el resultado sea peor. A cambio, el indicador que hay al lado informa del resultado medido sobre la imagen actual. Justo después de abrir una imagen, el valor inicial de esta casilla se decide midiendo la imagen; si antes de que termine esa medición cambia la casilla o pulsa 「Automático」, la medición que termine tarde no toca esa elección.

### Conviene saber

- Una imagen que ya se ha reducido y vuelto a guardar muchas veces ha perdido los detalles que tenía, y no se pueden recuperar. Upscaly solo despliega de la forma más verosímil la información que queda; no inventa caras ni letras que no existen.
- Las imágenes que ya eran borrosas de origen (una imagen que ya se ha ampliado una vez, una captura de una pantalla ampliada) conviene probarlas con 「Restauración de originales blandos」(무른 원본 되살리기). Si se aplica a una imagen nítida, al reducir pierde detalles, así que compare el resultado con el original mediante la comparación con el original.
- Para logotipos y planos de los que exista un original vectorial (SVG, AI), siempre es mejor usar ese original.
- Al ampliar 8×, el resultado tiene cientos de megapíxeles y tarda mucho. El indicador de progreso muestra el tiempo restante.
- El 「Promedio de orientaciones」 de la restauración aprendida es más preciso con 8 orientaciones, pero tarda 8 veces más. Si tarda demasiado, bájelo a 1 orientación. Los preajustes y 「Automático」 no cambian este valor, así que lo elige usted.
- En los navegadores que no pueden usar WebAssembly SIMD, la restauración aprendida se calcula por una vía lenta. Solo es más lenta; el resultado es el mismo.
- El pequeño botón **?** del extremo derecho de la barra superior (o la tecla <kbd>?</kbd>) abre la ayuda en una pestaña nueva. Las pestañas de arriba cambian entre **Ayuda** (도움말, en lenguaje sencillo), **Manual** (설명서, todas las funciones) y **Artículo para desarrolladores** (개발자 논고, el original coreano de este documento). Mantén los tres archivos (`help.html`, `instruction.html`, `paper.html`) en la misma carpeta que `upscaler.html`. Los documentos están en coreano.

---

## 2. Principios

### 2.1 Ampliar no crea información

Una imagen digital es un conjunto de muestras de una escena continua tomadas a intervalos regulares. Los patrones más finos que el intervalo de muestreo nunca llegaron a registrarse. Por eso la esencia de la ampliación es «cómo rellenar el espacio entre muestras», y según cómo se rellene aparecen defectos como desenfoque, escalones o ringing.

Upscaly sigue tres principios al elegir cómo rellenar. Los dos primeros son restricciones de la etapa de restauración (interpolación → límite de celda → consistencia) y se cumplen cuando están activadas las casillas correspondientes (「Bloquear ringing y halos」(링잉·후광 차단), 「Corrección de consistencia con el original」(원본 정합 보정)).

1. **No crear extremos nuevos.** Cada píxel restaurado queda entre el valor más oscuro y el más claro de la celda 2×2 del original a la que pertenece (límite de celda). El ringing y los halos son extremos que no estaban en el original, así que en esta etapa no aparecen.
2. **Al reducir de nuevo se obtiene el original.** Se ajusta la imagen restaurada para que, al reducirla con el promedio de área de la luz, coincida con el original (corrección de consistencia con el original). Es decir, no contradice la información del original.
3. **Los contornos se rellenan siguiendo su dirección.** Mezclar en dirección transversal al contorno lo desenfoca, y mezclar a lo largo de los ejes crea escalones. Se lee la dirección en la que se extiende el contorno y se rellena solo en esa dirección (DCCI).

Es difícil cumplir las dos restricciones (1 y 2) a la vez: al ajustar una, la otra se desvía un poco. Por eso se usa una proyección alterna que las ajusta por turnos ([4.6](#46-proyección-alterna)).

La máscara de enfoque, el suavizado direccional, el redibujado de contornos y la restauración de textura que vienen después de la restauración son etapas que pulen el resultado para la vista y no vuelven a respetar estas dos restricciones. Por eso, el resultado final con ellas activadas puede salirse un poco del rango de la celda del original o diferir un poco del original al reducirlo. El «error de consistencia de la ampliación» que muestra la pantalla se mide con el valor anterior a estas correcciones. Preajustes como 「Intervención mínima · Lanczos puro」(최소 개입 · 순수 Lanczos) desactivan ambas restricciones.

Si se elige la restauración aprendida como núcleo, el resultado de la red ocupa el lugar de la interpolación. El preajuste 「Restauración aprendida · red neuronal pequeña」(학습 복원 · 작은 신경망) desactiva el límite de celda, la consistencia, el enfoque y el suavizado, porque aplicados después de la red alejaban más el resultado de la respuesta correcta ([9.12](#912-restauración-aprendida-decisiones-de-diseño)). Aun así, el resultado casi no se aparta de la información del original. En los fragmentos de validación con entrada limpia, la diferencia con la entrada al reducir de nuevo el resultado fue de 1.3 niveles a 4× · 0.5 niveles a 2×, y la del resultado del 「Automático」 de la versión anterior (v1.3.1; en adelante, el 「Automático」 anterior) fue de 5.0 · 4.1 niveles. Es decir, aunque no se impongan aparte las restricciones, la estimación aprendida va hacia donde no contradice al original. El principio de esta estimación se explica en [2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado).

### 2.2 La luz se mezcla en luz lineal

Los valores guardados para la pantalla (sRGB) están curvados para ajustarse al ojo humano. Para mezclar la luz de dos píxeles hay que hacerlo con la cantidad real de luz (luz lineal), no con estos valores curvados. Si se interpola directamente sobre los valores curvados, el límite entre una zona clara y una oscura se oscurece y se empasta. Upscaly calcula por defecto en luz lineal y solo vuelve a sRGB al guardar. Si se desactiva la casilla 「Calcular en luz lineal」(선형광에서 계산), se calcula directamente en el espacio gamma (no recomendado).

Las imágenes transparentes se calculan con el color multiplicado por el alfa (premultiplicado). Además, en la preparación del original, en las etapas intermedias de la ampliación por etapas y en el cálculo final de teselas, **el alfa pasa exactamente por las mismas operaciones que el color.** Si el color y el alfa se filtraran de forma distinta, el color de los bordes semitransparentes se torcería al dividir después el color entre el alfa.

### 2.3 El desenfoque y el ruido se tratan antes de ampliar, a la resolución original

Las lentes de las cámaras y los escáneres captan la escena algo desenfocada, y los sensores y la compresión añaden ruido. Estos defectos se producen a la resolución original, así que lo correcto es deshacerlos a la resolución original. Si se tratan después de ampliar, los defectos ya han crecido también, y es más difícil y más lento.

- El **desenfoque** se estima a la inversa con la deconvolución de Richardson–Lucy. Casi toda la razón por la que la imagen ampliada parece más nítida que el original está aquí.
- El **ruido** se elimina tomando como referencia el espectro de ruido medido directamente en la imagen. Se conservan las componentes mayores que el ruido (contornos y texturas) y solo se reducen las que no se distinguen del ruido.
- Los **artefactos JPEG** se eliminan leyendo la tabla de cuantización del archivo. Los coeficientes DCT de la luminancia se devuelven para que no salgan del intervalo de cuantización del archivo original, de modo que no se borran los detalles registrados en el archivo. Esta garantía solo se aplica a la luminancia en esta etapa de proyección. Las componentes de color, y el suavizado de bloques, la limpieza de ruido, la deconvolución, la ampliación y el enfoque posteriores, pueden mover los coeficientes fuera del intervalo.

### 2.4 Las líneas se vuelven a dibujar

En los gráficos en los que dos colores se separan de forma tajante (logotipos, dibujo lineal, texto), los propios escalones del original tienden a conservarse como si fueran la «respuesta correcta». Upscaly busca estos límites y los redibuja como contornos de 1 píxel de anchura a la resolución ampliada. Toma la isolínea del 50 % del valor interpolado suave como posición del contorno y levanta el perfil según esa distancia (método de distancia con signo). El suavizado direccional endereza la forma del contorno y el redibujado levanta el perfil, así que usándolos juntos se obtienen líneas suaves, sin escalones y sin difuminarse.

### 2.5 Una textura inventada no es textura, sino grano

La ampliación no puede crear patrones más finos que la separación entre píxeles del original. Por eso la textura de la piel, la trama de los tejidos o las nervaduras de las hojas de una foto muy ampliada desaparecen y se ven lisas como la cera. La **cantidad** de textura perdida sí se puede estimar, porque en las imágenes naturales la energía contenida es parecida cada vez que la frecuencia espacial se duplica (el espectro de potencia es aproximadamente $`1/f^2`$). Con la intensidad de textura medida en la banda fina del original se puede calcular aproximadamente cuánta textura había en las octavas que faltan.

Pero la **posición y la forma** de la textura no están en el original. Lo que añade Upscaly es un ruido ajustado a esa cantidad, es decir, una textura fina como el grano de película. Como su posición no coincide con la respuesta correcta, cuanto más se acerca su energía a la correcta, mayor es la diferencia con el original (PSNR), y a la vista empieza a parecer más ruido que textura. Por eso la restauración de textura es una función opcional que 「Automático」 no toca, y se recomienda usarla a baja intensidad sobre superficies lisas como retratos, piel o tejidos. Para dibujar de forma verosímil incluso la forma de la textura hace falta un modelo generativo. La red de la restauración aprendida no es un modelo generativo, así que no dibuja esta clase de textura ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado), [11. Limitaciones](#11-limitaciones)).

### 2.6 Los escalones de 8 bits se ocultan con ruido fino

El procesamiento se hace en coma flotante, pero el PNG de 8 bits que se guarda normalmente solo registra 256 niveles de brillo. Si se amplía 8 veces un cielo suave, el brillo que en el original cambiaba un nivel cada pocos píxeles se convierte en bandas de decenas de píxeles de anchura. Si justo antes de redondear se mezcla un ruido menor que medio nivel (tramado), los límites de las bandas se dispersan en una textura fina y dejan de verse. El ruido es un patrón que depende solo de las coordenadas de pantalla, así que es igual en todas las teselas, y se aplica por igual a los tres canales para que el gris siga siendo gris. Los valores que ya caen exactamente, como los de una superficie de color uniforme, no cambian.

### 2.7 El color de las fotos de móvil es más amplio que sRGB

Muchas fotos de móvil actuales se toman en la gama Display P3, más amplia que sRGB. Si se leen con un lienzo normal (sRGB), el navegador comprime dentro de sRGB los rojos y verdes intensos que quedan fuera, y el resultado ampliado sale más apagado que el original. Upscaly lee el perfil de color del archivo original y, si es de gama amplia, lo lee con un lienzo P3 y guarda también el resultado con un perfil P3. Display P3 usa la misma curva de transferencia que sRGB, de modo que el cálculo en luz lineal no cambia; solo difieren los primarios.

### 2.8 Cada imagen tiene su propia respuesta

Los ajustes adecuados para una foto estropean un dibujo lineal, y los adecuados para un dibujo lineal estropean una foto. La consistencia con el original es buena en fotos, pero en un dibujo lineal en el que dos colores se separan de forma tajante restaura como correctos los escalones del original. Por eso 「Automático」 primero identifica el tipo de imagen (clasificador de 9 clases), parte del preajuste adecuado para ese tipo y ajusta los detalles con valores medidos sobre esa imagen. Para ampliaciones grandes usa valores hallados explorando un espacio de 1.52 billones de configuraciones ([9.4](#94-exploración-de-la-restauración-a-gran-escala)).

Con la llegada de la restauración aprendida, la secuencia de 「Automático」 tiene una capa más. Tras fijar, a partir de la clasificación en 9 clases, el preajuste, las mediciones y los valores explorados, cambia a la restauración aprendida si la combinación de clase, factor y entrada es una de las adoptadas ([3.6](#36-automático), [4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)). Los pesos y la configuración de percepción no se eligen por clase, sino por cuatro grupos de pesos (imágenes naturales · gráficos vectoriales · texto y pantallas · cómic), porque el clasificador de 12 subclases y grupos casi siempre se equivoca dentro del mismo grupo (en la validación cruzada con el material real, 67.6 % por 9 clases y 94.9 % por grupos). La decisión de 9 clases se dejó tal como la da el clasificador anterior: los preajustes y los valores explorados están ajustados a esa decisión, y al cambiar solo la decisión por la del clasificador nuevo el resultado empeoraba ([9.14](#914-clasificador-de-subclases-y-grupos)).

### 2.9 Precisión y percepción son objetivos distintos

El resultado más cercano al original (el de PSNR más alto) no es el que se ve más nítido. La ampliación embota incluso los contornos que la resolución de origen puede contener (pendiente de contorno 0.81× la de la referencia) y debilita el contraste a la escala de unos pocos píxeles de origen (0.94×). El ojo percibe ambas cosas como nitidez. Por eso hay dos objetivos. 「Precisión」 es la restauración de siempre; 「Percepción」 devuelve, sobre ella, estas dos magnitudes al nivel de la referencia. No crea nuevos extremos, así que no aparecen bordes blancos, ni dibuja textura que el original no tenía. A cambio, las cifras frente al original bajan un poco ([4.21](#421-nitidez-percibida), [9.10](#910-nitidez-percibida)).

Cuál de los dos se ve mejor no se puede decidir solo con cifras, así que se comprobó con una evaluación perceptiva. Nueve evaluadores (modelos de lenguaje que ven imágenes) descartaron los candidatos con defectos claros, 31 eligieron el mejor y 11 decidieron el primer puesto de cada fragmento ([9.15](#915-evaluación-perceptiva)). Con entrada limpia a 4× sobre la base de la restauración aprendida, 「Precisión」 tal cual y percepción al 50 % recibieron más votos que percepción al 100 % · 150 % (en número de votos de los 42 evaluadores de las rondas 2 y 3, 31 % · 27 % frente a 21 % · 21 %). A 2× no se pudo distinguir entre los candidatos basados en la restauración aprendida. Por eso, cuando 「Automático」 elige la restauración aprendida en 「Percepción」, ajusta la intensidad de percepción a 0 % para imágenes naturales · gráficos vectoriales · texto y pantallas, y a 50 % para cómic. 0 % significa que no se añade el procesamiento de percepción.

Al ver muy ampliado el resultado de la restauración aprendida queda un mosaico tenue del tamaño de la celda (el recuadro que ocupa un píxel del original): la cuadrícula de celdas. Es una propiedad de la estimación que minimiza el error ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado)), así que en cifras es la respuesta acertada, pero a la vista parece una cuadrícula. Por eso solo se elimina cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 % ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas)). En las imágenes en las que 「Automático」 ajusta la intensidad a 0 % tampoco se aplica la eliminación de la cuadrícula, y queda el resultado de la restauración aprendida tal cual.

### 2.10 Un promedio aprendido no es un detalle inventado

La restauración aprendida usa, en lugar de reglas fijadas por una persona (interpolación direccional, límite de celda, enfoque), respuestas aprendidas de ejemplos. Se toman pares formados por una imagen reducida a partir de un original (entrada) y ese original (respuesta correcta), y se entrena una pequeña red convolucional para que, viendo los 15×15 píxeles del entorno en la entrada (campo receptivo $`R = 7`$), acierte los $`s \times s`$ píxeles del original de esa posición. Lo que la red aprende es «los originales con este patrón eran, en promedio, así».

Hay muchos originales $`x`$ que se reducen a la misma entrada $`y`$. De ellos, la respuesta que minimiza la media del error al cuadrado (la que maximiza el PSNR) es el promedio de esos originales, es decir, la media condicional $`\hat{x} = \mathrm{E}[x \mid y]`$. La red aprende hacia esa respuesta (la pérdida empieza siendo Charbonnier y en el último 15 % pasa al error cuadrático). Por eso, donde la entrada determina la respuesta (trazos rectos, contornos nítidos) da esa respuesta, y donde no se puede saber da un promedio verosímil. En eso se diferencia de un modelo generativo, que elige un original verosímil y lo dibuja. El promedio puede ser menos nítido, pero no inventa texturas ni letras que no estaban en el original.

El aprendizaje tenía que hacerse a la resolución original. Primero se probó a poner un filtro aprendido encima del resultado del motor (filtro aprendido a la resolución del resultado, al estilo de RAISR), pero no hubo ganancia, porque en un plano que ya ha pasado por la consistencia y el límite de celda queda poca información por extraer ([9.12](#912-restauración-aprendida-decisiones-de-diseño)). Una red pequeña que mira directamente el entorno de los píxeles del original subió el PSNR medio respecto al 「Automático」 anterior en todos los factores del benchmark con imágenes reales ([9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)).

La red aprende también a quitar el desenfoque y los artefactos JPEG. Los pesos para JPEG se entrenan con entradas reducidas con el promedio de área y pasadas después por desenfoque y compresión JPEG, y reciben como entrada la calidad leída de la tabla de cuantización del archivo. Como la entrada de la red está a la resolución original, es un trabajo que se hace en el mismo sitio que el «antes de ampliar, a la resolución original» de [2.3](#23-el-desenfoque-y-el-ruido-se-tratan-antes-de-ampliar-a-la-resolución-original). Por eso el preajuste 「Restauración aprendida · red neuronal pequeña」 desactiva también la limpieza de ruido y la deconvolución.

Del mismo principio se siguen tres cosas. Primera: la parte en que la red se equivoca de forma algo distinta según la orientación no es respuesta, sino vaivén de la estimación. Si se promedian varias respuestas obtenidas volteando la imagen o intercambiando ancho y alto, esa parte se cancela (promedio de orientaciones (autoensamblado), [4.23](#423-promedio-de-orientaciones)). Segunda: en una entrada gris no hay base para decidir el color, así que el resultado también debe ser gris (ajuste al gris, [4.24](#424-ajuste-al-gris)). Tercera: la entrada fija el promedio de la celda, pero la variación dentro de la celda es incierta. Una estimación que promedia aplana el interior de la celda, y por eso queda una cuadrícula de celdas tenue ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas)). Esto último no se debe a falta de entrenamiento: es una propiedad de la estimación de error mínimo. En un ampliador ajustado por mínimos cuadrados lineales, el indicador de cuadrícula fue aún mayor que en la red ([9.13](#913-ajuste-al-gris-y-eliminación-de-la-cuadrícula-de-celdas)).

### 2.11 El punto de partida es lo que contiene la imagen, no el número de píxeles

El factor se multiplica por el número de píxeles del original. Pero hay imágenes que no contienen tantos datos como píxeles tienen: una imagen que ya se ha ampliado una vez, una captura de una pantalla ampliada, una imagen desenfocada o empastada. En estos **originales blandos** el espacio entre píxeles ya está relleno por interpolación, de modo que la banda más fina (la octava superior) está vacía. Si se amplían tal cual, esa banda vacía se interpola una vez más y el resultado crece igual de blando.

En la restauración aprendida el problema es aún más claro. La red aprendió con entradas reducidas con el promedio de área, es decir, nítidas a nivel de píxel ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado)). Las pendientes suaves de una entrada blanda no están entre los patrones que la red aprendió. La red toma esa suavidad por la forma del original y la amplía tal cual, así que el resultado es casi igual que el de una interpolación sin correcciones.

La solución es **reducir primero la imagen al tamaño que realmente contiene**. Si una imagen ampliada 2× se reduce a ½, se acerca a la imagen original, pequeña y nítida, y vuelve a las condiciones con que aprendió la red. Desde ahí, ampliarla de una vez con la red de 4× da el 2× del original. Reducir es tirar información, pero si solo se tira la banda vacía no se pierde nada.

Lo que contiene la imagen se mide reduciéndola y volviendo a ampliarla. Se mide la diferencia $`E_r`$ entre el original y la imagen reducida a $`1/r`$ y vuelta a ampliar, y se compara con lo que se pierde en la octava inferior.

```math
\kappa_r = \frac{E_r}{E_{2r} - E_r}
```

En una imagen nítida a nivel de píxel hay energía también en la octava superior, así que $`\kappa_2`$ es grande. Una imagen ampliada 2× casi no pierde nada al reducirla a ½, así que $`\kappa_2`$ es pequeño (en las simulaciones, 0.38 o más en las imágenes nítidas y 0.16 o menos en las ya ampliadas, [4.28](#428-detección-y-restauración-de-originales-blandos)).

Este principio tiene un coste. Si se reduce una imagen nítida, los detalles que se tiran no vuelven. En las 61 imágenes de exploración, reducir un original nítido a ½ y restaurarlo dio una media de −6.78 dB y empeoraron las 61 ([9.16](#916-restauración-de-originales-blandos)). Por eso 「Automático」 solo la activa tras medir la imagen y cuando está seguro, y no toca nada si hay aunque sea un solo fragmento nítido. El valor por defecto es desactivado.

---

## 3. Funcionamiento

### 3.1 Flujo general

```
Archivo ─▶ decodificación (orientación EXIF) ─▶ perfil de color (lienzo P3 si es de gama amplia) ─▶ cabecera JPEG (tabla de cuantización, muestreo) ─▶ recuadro del sujeto
                                              │
              「Automático」: imagen de análisis ─▶ clasificación en 9 clases ─▶ 12 subclases y grupos ─▶ preajuste + ajuste medido ─▶ valores explorados de restauración a gran escala / medición del suavizado direccional y de la ampliación por etapas
                         ─▶ adopción de la restauración aprendida (tabla de adopción + medición en la imagen) ─▶ configuración de percepción
                                              │
Preparación del original (resolución original) : plano en luz lineal (premultiplicado) ─▶ procesamiento del color ─▶ restauración DCT de precisión ─▶ suavizado de bloques ─▶ limpieza de ruido ─▶ deconvolución RL ─▶ etapas intermedias de la ampliación por etapas
                                              │
Cálculo de teselas (grupo de workers)   : interpolación (o restauración aprendida: promedio de orientaciones ─▶ ajuste al gris ─▶ eliminación de la cuadrícula de celdas si es 「Percepción」) ─▶ límite de celda ─▶ proyección alterna consistencia↔límite de celda ─▶ estadísticas
                         ─▶ máscara de enfoque ─▶ suavizado direccional ─▶ redibujado de contornos ─▶ (percepción) ─▶ (textura) ─▶ deshacer premultiplicación ─▶ codificación (tramado de 8 bits)
                                              │
                         caché de teselas (LRU) ─▶ pantalla / guardado PNG por filas de teselas (8 y 16 bits, sRGB o P3)
```

### 3.2 Carga

El archivo se decodifica primero con `createImageBitmap` (aplicando la orientación EXIF); si falla, se recurre a la Blob URL de `<img>` y después a una Data URL, por este orden. Los archivos de gama amplia ([2.7](#27-el-color-de-las-fotos-de-móvil-es-más-amplio-que-srgb)) se detectan antes de decodificar y usan primero la vía `<img>` (Blob URL y, si falla, Data URL); solo si ambas fallan se recurre a `createImageBitmap`. El motivo es que la conversión de color predeterminada de `createImageBitmap` varía de un navegador a otro y puede recortar a sRGB. Con archivos grandes, el navegador puede tardar de verdad decenas de segundos, así que el tiempo límite se fija en proporción al tamaño del archivo (45 s + 9 s por MB, máximo 5 minutos). En ninguna vía queda una espera sin terminar.

Si es JPEG, solo se lee la cabecera para obtener la tabla de cuantización, la relación de muestreo (4:2:0, etc.), la calidad estimada y la orientación EXIF. Los datos entrópicos no se descodifican. Si el decodificador ha aplicado la orientación EXIF se comprueba por el ancho y el alto del resultado decodificado, y la cuadrícula JPEG de 8×8 se vuelve a alinear según la orientación de visualización.

También se busca el perfil de color en el archivo (se siguen las cabeceras de fragmentos, chunks y cajas y solo se lee lo necesario, de modo que se encuentra aunque haya metadatos grandes o cajas de imagen delante). En JPEG es el fragmento APP2 `ICC_PROFILE`; en PNG, los chunks cICP, iCCP y sRGB (con esta prioridad, sea cual sea su orden); en WebP, el chunk ICCP; en AVIF y HEIF, la caja colr asociada a la imagen principal. Si la gama es más amplia que sRGB, el lienzo del original se crea como `display-p3`, se dibuja sobre él y en la línea de información se indica «Display P3». Si el navegador no admite lienzos P3, se lee en sRGB como antes.

Para cada imagen, el original se reduce a unos 360 px y se buscan masas de prominencia (distancia al color medio) para formar el recuadro del sujeto. Se puede ver con el botón 「Sujeto」(피사체) de la pantalla.

### 3.3 Preparación del original (`prepareSource`)

Aquí se hacen todas las correcciones que terminan a la resolución original. Si 「Restauración de originales blandos」 está activada, reduce la imagen después del paso 4 (suavizado de bloques JPEG) y antes de la limpieza de ruido y, según la vía, aquí mismo la restaura hasta el tamaño original ([3.11](#311-restauración-de-originales-blandos)). El resultado se guarda en caché junto con la clave de los ajustes, hasta los dos más recientes, de modo que aunque el resultado ampliado salga de la caché se reutiliza si los ajustes son los mismos.

1. **Plano en luz lineal.** El sRGB de 8 bits se convierte a luz lineal con una tabla de 256 entradas y, si hay alfa, el color se multiplica por el alfa.
2. **Procesamiento del color.** Solo si la intensidad del balance de blancos no es 0 (por defecto, 0).
3. **Restauración DCT de precisión.** Limpia el original con el espectro de ruido y la tabla de cuantización JPEG. Se reparte en bandas entre los workers y la cuadrícula DCT se fija a coordenadas globales, de modo que no hay costuras en los límites de las bandas.
4. **Suavizado de bloques JPEG.** Solo alisa los saltos en posiciones múltiplos de 8 cuando son menores que la variación del entorno.
5. **Limpieza de ruido.** Promedia solo entre vecinos de brillo parecido (filtro bilateral). El alfa también se promedia con los mismos pesos.
6. **Deconvolución RL.** El alfa también pasa por el mismo número de iteraciones.
7. **Etapas intermedias de la ampliación por etapas.** Si un factor grande se divide en dos o más, aquí se amplía hasta antes de la última etapa. DCCI usa la interpolación direccional también en las etapas intermedias, y el pixel art restaura los contornos en cada etapa. El alfa pasa por los mismos pesos direccionales, límite de celda y enfoque entre etapas que el color. La referencia del límite de celda y de la consistencia de la etapa final es el **original**, no la imagen intermedia.

### 3.4 Cálculo de teselas (`renderTile`)

El resultado se calcula dividido en teselas (de 512 a 1024 px según el factor; con factores enteros, múltiplo del factor). Cada tesela recibe el fragmento del original que necesita (soporte de interpolación + margen de consistencia + margen del campo de direcciones y del modelo de contornos) y se calcula de forma independiente, de modo que el resultado es el mismo sea cual sea la tesela que se calcule primero.

1. **Interpolación.** Con DCCI se amplían todos los canales a la vez (`dcciStageMulti`). Los pesos direccionales se calculan una sola vez en el plano guía (luminancia gamma + término de contorno del alfa) y se comparten entre canales. Después se ajusta al factor exacto con Catmull-Rom. Si el núcleo es la restauración aprendida, el resultado de la red ocupa el lugar de la interpolación (`cnnRegion`, [3.10](#310-restauración-aprendida)). Las etapas posteriores (límite de celda, consistencia, máscara de enfoque, suavizado direccional, redibujado de contornos, percepción, textura) se aplican encima según los ajustes, pero el preajuste 「Restauración aprendida · red neuronal pequeña」 las desactiva todas, porque aplicadas después de la red empeoraban el resultado ([9.12](#912-restauración-aprendida-decisiones-de-diseño)).
2. **Límite de celda.** Se recorta con el mínimo y el máximo por canal de la celda 2×2 del original.
3. **Proyección alterna de la corrección de consistencia y el límite de celda.** Se proyecta dos veces por turnos (si el límite de celda está desactivado, una sola vez la consistencia). Cada pasada se resuelve en una región 7 píxeles más ancha que la región de resultado, de modo que ninguna pasada lee fuera de la cuadrícula de coeficientes.
4. **Estadísticas.** Para mostrar en pantalla la diferencia con el original al reducir el resultado (error de consistencia de la ampliación), se mide con el valor anterior a las correcciones.
5. **Máscara de enfoque.** Suprime los halos con un limitador de rodilla proporcional a la amplitud local.
6. **Suavizado direccional.** Promedia solo en la dirección tangente hallada con el tensor de estructura del original.
7. **Redibujado de contornos.** Vuelve a dibujar contornos de 1 píxel de anchura con la distancia con signo.
8. **Nitidez percibida.** Solo cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 %, sube la pendiente de los contornos y el contraste local en la luminancia, sin superar nunca el rango de brillo del entorno ([4.21](#421-nitidez-percibida)). Una intensidad de 0 % significa que no se añade nada (`cfg.pop` = 0), y el resultado es igual que en 「Precisión」. Si el núcleo es la restauración aprendida, con la misma condición (「Percepción」, intensidad mayor que 0 %) se aplica también la eliminación de la cuadrícula de celdas. No se aplica aquí, sino sobre la salida de la red del paso 1 ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas)).
9. **Restauración de textura.** Solo si está activada: añade al resultado la textura fina que le falta, según la intensidad de textura medida en el original. En la ampliación por etapas se mide en el original, no en la imagen intermedia. No se usa con el vecino más próximo, que replica el original tal cual, ni con el núcleo de pixel art, que conserva la paleta; en esos casos el control deslizante también se desactiva.
10. **Deshacer la premultiplicación y codificar.** Se convierte a 8 bits para la pantalla y a 8 o 16 bits para guardar. En 8 bits, si el tramado está activado (por defecto), justo antes de redondear se mezcla un ruido fino determinado por las coordenadas. La pantalla y el guardado en 8 bits usan las mismas teselas, así que se guarda exactamente lo que se ve.

El grupo de workers lanza tantos como núcleos − 1 (máximo 8), y si no responden en 5 segundos se calcula en el hilo principal con el mismo motor. El motor (`ENGINE_FACTORY`) es un conjunto de funciones de cálculo puras, así que el mismo código se carga también como worker mediante Blob URL. Los pesos de la restauración aprendida se registran en el motor del hilo principal la primera vez que se usan y se envían una vez a cada worker por mensaje (`cnnSetModel`). Los workers, el hilo principal y el guardado calculan con los mismos pesos y en el mismo orden, así que los valores son iguales ([9.1](#91-invariantes)).

### 3.5 Ampliación por etapas

Es el método de ampliar un factor grande en varias veces. Se elige entre: primero 2×, primero el factor grande, equilibrado (primero el menor o primero el mayor), uniforme (√×√) y tres etapas. Se puede aplicar enfoque entre etapas. El indicador reduce el centro de la imagen actual por el factor objetivo con el promedio de área de la luz, compara con el original (PSNR) la ampliación de una sola vez y la ampliación por etapas con el método actual, e indica si el estado actual de la casilla es el mejor. El resultado se recuerda por imagen y ajustes. La restauración aprendida no se usa junto con la ampliación por etapas, porque la red ve de una vez la entrada a la resolución original. Si el núcleo es la restauración aprendida, la casilla 「Ampliar por etapas」 queda bloqueada y, aunque estuviera marcada, se procesa de una sola vez. En el lugar del indicador se lee 「La restauración aprendida no se divide」(학습 복원은 나누지 않습니다).

### 3.6 Automático

1. **Análisis.** Si el lado largo supera 1024, se reduce a la mitad con promedios 2×2 y después con promedios de caja de factor entero hasta 512 o menos, y en esa imagen de análisis se miden 27 características: tensor de estructura (proporción de textura, bordes alineados con los ejes), bordes fuertes y líneas de contorno, periodo de las líneas de texto, rectas largas, composición de color y brillo, residuo plano de bloques 8×8 en un fragmento a resolución original, cuadrícula de ampliación por vecino más próximo, número de colores del original, tramas de puntos, etc.
2. **Clasificación.** Una regresión logística multinomial elige entre fotografía, ilustración, pintura, cómic, dibujo lineal, documento, UI, logotipo y pixel art. El pixel art no se decide por probabilidad sino por estructura (cuadrícula de vecino más próximo de factor entero, o paleta reducida a 1×). En pantalla se muestran los motivos que impulsaron la decisión (contribución de cada característica a la diferencia de logits entre el primero y el segundo).
3. **Subclases y grupos.** Sobre las mismas 27 características se aplica una vez más un clasificador de 12 subclases (`autoFine`, `AUTO_FINE`, [4.26](#426-clasificador-de-12-subclases-y-grupos)). Sumando las probabilidades de las subclases se obtiene uno de los cuatro grupos de pesos (imágenes naturales · gráficos vectoriales · texto y pantallas · cómic). La decisión de 9 clases sigue siendo la del clasificador del paso 2 ([9.14](#914-clasificador-de-subclases-y-grupos)). El grupo solo se usa para elegir los pesos de la restauración aprendida (paso 7) y la configuración de percepción (paso 8); si la confianza del grupo es inferior a 0.7 (`AUTO_ROUTE_MIN`), se usan los pesos generales y la configuración global (all). En la nota aparecen como 「Subclase: …」(세부: …) y 「Grupo: … %」(묶음: … %).
4. **Preajuste y ajuste medido.** Parte del preajuste adecuado para el tipo y, según el ruido (mediana del laplaciano en zonas planas), la anchura de los bordes, el contraste de la cuadrícula de 8 px y la calidad JPEG, ajusta las iteraciones y la σ de la deconvolución, la restauración JPEG, el suavizado de bloques, etc.
5. **Valores explorados de restauración a gran escala.** Si el tipo y el factor cumplen las condiciones de validación, se usan tal cual los ajustes hallados por exploración (`AUTO_BIG`). Fotografía, dibujo lineal, UI y pintura desde 2×; documento desde 4×. Logotipo y cómic solo desde 2× y cuando el archivo es JPEG, porque con entradas limpias no superaron la validación ([9.4](#94-exploración-de-la-restauración-a-gran-escala)). Para ilustración no se usan.
6. **Medición por imagen.** Si no se usan los valores explorados, en los gráficos (salvo fotografía y pixel art) se elige la intensidad del suavizado direccional midiéndola en esa imagen (`autoAA`) y después se miden todos los métodos de ampliación por etapas y se elige el mejor (`autoStage`).
7. **Adopción de la restauración aprendida.** Solo se considera cuando el factor de ancho y alto es 2, 3, 4, 6 u 8× y el archivo es JPEG o de un formato sin pérdida (PNG, BMP, GIF). La combinación de clase + factor + entrada (c para imagen limpia, q para archivo JPEG) tiene que estar en la tabla de adopción (`AUTO_CNN`). La tabla contiene las 69 combinaciones que, en los fragmentos de validación del benchmark con imágenes reales, superaron la regla de adopción frente al 「Automático」 anterior ([4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)). Con un archivo JPEG se cambia directamente a la restauración aprendida según la tabla. Esta decisión se toma antes que el paso 6 y, si se cambia, las mediciones del paso 6 se omiten. Con una imagen limpia se compara una vez más, sobre esa imagen, con los ajustes fijados hasta el paso 6: se reduce el centro por el factor, se vuelve a ampliar y solo se cambia si el PSNR es mayor. No se usa con WebP, AVIF ni HEIC con compresión con pérdida. Los pesos están pensados para elegirse según el grupo del paso 3, pero en v1.4.0 solo van incluidos cuatro juegos de pesos generales, así que siempre son los pesos generales. Si se cambia, al final de la nota se añade 「La elección final es la restauración aprendida (…)」; si tras medir se decide no usarla, se anota el motivo (「La restauración aprendida no se usa porque, medida en esta imagen, no resulta mejor (… dB)」(학습 복원은 이 그림에서 재 보니 더 낫지 않아 쓰지 않음(… dB))).
8. **Configuración de percepción.** Solo cuando el objetivo es 「Percepción」 y en el paso 7 se ha fijado la restauración aprendida, la intensidad de percepción se ajusta al valor elegido en la evaluación perceptiva (`AUTO_POP`, `applyAutoPop`): 0 % (no se añade nada) para imágenes naturales · gráficos vectoriales · texto y pantallas, y 50 % para cómic. Si la confianza del grupo es inferior a 0.7, se usa el 0 % global (all) ([9.15](#915-evaluación-perceptiva)). Al final de la nota se añade 「Percepción: configuración elegida en la evaluación (…)」(체감: 심사에서 뽑힌 셋업(…)). Si no se ha cambiado a la restauración aprendida, la intensidad queda como estaba.

Antes del análisis hay un paso 0. Si el factor está fijado y es mayor que 1×, primero se mide si la imagen es un original blando (`autoSoft`, [3.11](#311-restauración-de-originales-blandos)). Si se juzga que lo es a 2× de ancho y alto, se activa la restauración reduciendo a ⅔ o ½, se fija el preajuste 「Restauración aprendida · red neuronal pequeña」 y se saltan los pasos 5 a 7 (porque solo se validó la configuración en que la red va de una vez desde la imagen reducida hasta el objetivo). El análisis de los pasos 1 a 3 se hace sobre la imagen reducida, y si la imagen reducida se clasifica como pixel art, no se activa. La configuración de percepción del paso 8 se aplica igual. 「Automático」 decide este ajuste siempre de nuevo, de modo que incluso un valor activado a mano pasa, al pulsar 「Automático」, al valor medido en esa imagen.

Las peticiones automáticas llevan un número, de modo que una medición anterior que termine tarde no se aplica a una imagen abierta después. Si se cambia el factor después del modo automático, se avisa para que se vuelva a pulsar. Lo que 「Automático」 no cambia es el objetivo (「Precisión」 o 「Percepción」), la restauración de textura, el procesamiento del color, 「Calcular en luz lineal」 y el promedio de orientaciones de la restauración aprendida. Tampoco cambia la intensidad de percepción, salvo en el caso del paso 8.

### 3.7 Factor automático

Elige, entre 3× y 8×, el mayor factor cuyo renderizado está **garantizado**. Al pulsar 「Automático」 en la fila del factor, el factor pasa de inmediato al mayor garantizado con los ajustes actuales. Garantizado significa que la memoria máxima de todo el proceso está dentro del 80 % del presupuesto de memoria, que lo que sobra es mayor que la caché mínima y que el resultado está dentro del límite de guardado. También se cuentan el PNG comprimido que se acumula en memoria durante el guardado (tasa de compresión máxima medida en 47 imágenes del conjunto de datos, con un margen del 10 %) y el original preparado de una imagen anterior que siga en la caché. Como los ajustes que elige 「Automático」 (preajuste, valores explorados de restauración a gran escala, ampliación por etapas) cambian con el factor, y con ellos el presupuesto, 「Automático」 aplica de verdad, empezando por los factores grandes, los ajustes de cada factor y elige el primero que queda garantizado. Al decidir la ampliación por etapas midiéndola en esta foto, también elige solo métodos dentro de la garantía. Una vez elegido, el límite de la caché de teselas se reduce realmente a ese valor. Si ni siquiera 3× está garantizado, se recurre al mayor factor garantizado por debajo de él. Con un archivo JPEG, si la combinación está adoptada, la restauración aprendida se usa sin medir ([3.6](#36-automático)); por eso, aunque los ajustes del motor de ese factor no queden garantizados, se vuelve a comprobar con el presupuesto de los ajustes de la restauración aprendida y, si queda garantizado, se elige ese factor (`cnnCellFor`, `cnnSetFor`). Con una imagen limpia, el factor se elige con el presupuesto de los ajustes del motor y después se mide la restauración aprendida y se cambia (limitación conocida, [11. Limitaciones](#11-limitaciones)). En ambos casos, si la restauración aprendida no queda garantizada con ese factor, no se usa, y en la nota se lee 「La restauración aprendida no se usa porque su renderizado no está garantizado con este factor」(학습 복원은 이 배율에서 렌더링이 보장되지 않아 쓰지 않음). Los términos de presupuesto de la restauración aprendida (400 B por píxel del fragmento del original que cada worker pasa a la red; 610 B con promedio de orientaciones) están en [4.16](#416-presupuesto-de-renderizado).

### 3.8 Guardado

Si el navegador admite `CompressionStream('deflate')`, se comprime cada fila de teselas (en 16 bits, bandas de 128 filas) y el PNG se construye encadenando los fragmentos. En 8 bits se reutilizan las teselas de la caché; en 16 bits se recalcula cada banda. No se crea ningún lienzo grande que contenga el resultado completo, pero los fragmentos comprimidos se acumulan en memoria hasta terminar el guardado y se exportan como un solo archivo. El archivo incluye un chunk de espacio de color y un chunk iTXt `Software` (UTF-8) con el núcleo y el factor. El chunk de espacio de color suele ser sRGB; en las imágenes leídas en P3 es cICP (primarios 12 = Display P3, transferencia 13 = curva sRGB) junto con un perfil ICC Display P3 equivalente (iCCP). Los programas que leen cICP usan ese chunk; los que no, usan el ICC. Los navegadores sin compresión en flujo solo pueden guardar en 8 bits: reúnen el resultado en un único lienzo y lo guardan con el codificador del navegador, y si se supera el límite del lienzo aprenden el límite real de ese dispositivo. En estos navegadores, si se elige guardar en 16 bits, el guardado falla.

### 3.9 Procesamiento del color

El procesamiento del color es una función aparte de la ampliación y su valor predeterminado es 0. Al pulsar 「Color automático」(색 자동), el color de la iluminación se estima con tres métodos (media, bordes, zonas claras) y la intensidad del balance de blancos se fija solo en la medida en que los tres coinciden. Una dominante de iluminación real tiñe incluso las zonas claras, de modo que los tres crecen juntos, mientras que el color propio del sujeto, como un gato naranja o una puesta de sol, solo arrastra la media. Los colores de ilustraciones, pinturas, UI, logotipos y pixel art se consideran intencionados y no se corrigen. El brillo global se mantiene y la ganancia de cada canal se limita a 0.55–1.8.

### 3.10 Restauración aprendida

Si se elige como núcleo 「Restauración aprendida · red neuronal pequeña (base 2, 3 y 4×)」 o 「Automático」 la adopta ([3.6](#36-automático)), el resultado de una pequeña red convolucional ocupa el lugar de la interpolación. La estructura de la red, las fórmulas y los motivos del diseño están en [4.22](#422-restauración-aprendida-pequeña-red-convolucional)–[4.25](#425-eliminación-de-la-cuadrícula-de-celdas); aquí se describe por orden la vía de ejecución. A 1× no se amplía, así que la red no se usa.

1. **Carga de los pesos.** Los pesos van en base64 en el bloque CNN-MODELS, al final de `upscaler.html` (`CNN_MODELS`). En v1.4.0 van incluidos cuatro juegos de pesos generales: `g2c` y `g2q` son redes de 2×, `g4c` y `g4q` redes de 4×; c es para imágenes limpias y q para JPEG. La primera vez que se usan se decodifican una vez, se registran en el motor del hilo principal y se envían a cada worker por mensaje (`cnnSetModel`). Durante la ejecución no se conecta a ningún sitio.
2. **Núcleo de convolución.** La convolución se calcula con un núcleo WebAssembly SIMD (`CNN_WASM`, también en base64 dentro del archivo). En los navegadores que no pueden usar WebAssembly SIMD se recurre a la versión JS, que calcula en el mismo orden. Solo es más lenta; el resultado es idéntico bit a bit ([8. Optimización](#8-optimización)), y así se indica en la nota que hay bajo el núcleo.
3. **Elección del modelo** (`cnnKeyFor`). Se decide por este orden: la entrada (q si el archivo es JPEG, c si no), el factor (la red más pequeña cuyo factor sea igual o mayor que el de ancho y alto; por encima de 4, la red de 4×) y el grupo de pesos (si no van incluidos los pesos especializados de ese grupo, los pesos generales). En la lista de opciones (「Modelo de restauración aprendida」) solo aparecen los que van incluidos, así que en v1.4.0 hay una sola: 「General (todas las imágenes)」.
4. **Entrada.** El fragmento del original que recibe la tesela se convierte a valores sRGB. A los pesos para JPEG se les pasa además, como cuarto canal (plano de calidad), la calidad estimada a partir de la cabecera del archivo ([3.2](#32-carga)). Si, por no ir incluidos los pesos para imágenes limpias, una imagen que no es JPEG recibe los pesos para JPEG, se le pasa la calidad más alta (98). Con los cuatro juegos incluidos en v1.4.0 este caso no se da.
5. **Teselas.** En el borde de la imagen se replican los píxeles del borde, y se añade alrededor un margen igual al campo receptivo para hacer una convolución sin relleno. Cada píxel del resultado depende solo de los 15×15 píxeles del original de su entorno, en coordenadas absolutas, de modo que, se corten como se corten las teselas, el mismo píxel tiene el mismo valor y las costuras entre teselas son 0 ([9.1](#91-invariantes)).
6. **Alfa.** Si hay alfa, el color premultiplicado se devuelve a color sin premultiplicar, y los tres canales de color y el alfa se pasan a la red por separado (`straightPlanes`). El color que sale de la red se vuelve a multiplicar por el alfa y se entrega a las etapas posteriores.
7. **Tres pasos después de la red.** El orden es promedio de orientaciones, ajuste al gris y eliminación de la cuadrícula de celdas. El promedio de orientaciones voltea y transpone la entrada en 4 u 8 orientaciones, devuelve cada salida a su posición y las promedia ([4.23](#423-promedio-de-orientaciones)). Por defecto son 8 orientaciones, y el tiempo crece con el número de orientaciones. El ajuste al gris deja en uno solo los tres canales de las celdas cuyo campo receptivo es todo gris (R = G = B) ([4.24](#424-ajuste-al-gris)). La eliminación de la cuadrícula de celdas solo se aplica cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 % ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas)). Después se recorta a [0, 1] y se devuelve a valores del espacio de trabajo (luz lineal).
8. **Otros factores.** Si el factor de la red es igual al objetivo, se usa tal cual. Si el objetivo es menor (3×, 1.25× y 1.5×, factor por superficie), se genera con la red mayor y se reduce con el promedio de área en el espacio de trabajo (luz lineal). 3× es el resultado de la red de 4× reducido. Si el objetivo supera 4 (6, 8 y 12×), el resultado de 4× se termina de ampliar con Catmull-Rom.
9. **Etapas posteriores.** Sobre el resultado de la red se aplican, según los ajustes, las etapas del cálculo de teselas a partir del paso 2 ([3.4](#34-cálculo-de-teselas-rendertile)). Las correcciones de la preparación del original (limpieza de ruido, deconvolución, restauración DCT de precisión), si están activadas, se aplican antes de entrar en la red. La red aprendió con entradas sin tocar, así que el preajuste 「Restauración aprendida · red neuronal pequeña」 desactiva todas las correcciones de antes y de después. No se usa junto con la ampliación por etapas ([3.5](#35-ampliación-por-etapas)).

### 3.11 Restauración de originales blandos

Hay dos ajustes: 「Tamaño de reducción previa」(먼저 줄일 크기) (`soft`: desactivado · 「Sin reducir」(줄이지 않음) · ⅔ · ½ · ⅓ · ¼) y 「Pesos al restaurar」(되살릴 때 가중치) (`softW`: 「Para imágenes limpias」(깨끗한 그림용) · 「Para desenfoque y JPEG」(흐림·JPEG용)). Lo blanda que es una imagen es una propiedad de esa imagen, así que se fija **para cada imagen por separado**. Al pasar a otra imagen vuelve el valor de esa imagen, los preajustes no cambian este valor y no se guarda en el navegador (al abrir de nuevo está desactivado). No se usa con los núcleos de vecino más próximo ni de pixel art. El principio está en [2.11](#211-el-punto-de-partida-es-lo-que-contiene-la-imagen-no-el-número-de-píxeles) y las fórmulas y la regla de detección en [4.28](#428-detección-y-restauración-de-originales-blandos).

1. **Reducción** (`softShrink`). Se hace en la preparación del original, después del procesamiento del color, la restauración DCT de precisión y el suavizado de bloques JPEG (estos tres necesitan la cuadrícula de píxeles original) y antes de la limpieza de ruido y la deconvolución. Se reduce a $`1/r`$ con el promedio de área en el espacio de trabajo ($`r`$ = 1.5 · 2 · 3 · 4). El píxel reducido $`x`$ es el intervalo $`[xr, (x+1)r)`$ del original. Si el tamaño del original no es divisible por $`r`$, se completa replicando el píxel del borde. Si hay alfa, el color se reduce todavía premultiplicado. Si el lado corto de la imagen reducida queda por debajo de 16 píxeles, se omite.
2. **De una vez** (`softOne`). Si el núcleo es la restauración aprendida y el factor de ancho y alto × $`r`$ es 4 o menos, la imagen reducida hace de original. La red va de una vez desde la imagen reducida hasta el tamaño objetivo (para 2× reduciendo a ½, una sola pasada de la red de 4×). No hay ampliación por etapas, y el cálculo de teselas toma la imagen reducida como original y funciona como de costumbre.
3. **Restaurar y luego ampliar** (`softRestore`). En los demás casos, la imagen reducida se restaura con la restauración aprendida hasta el tamaño original para obtener un 「original nítido」(선명한 원본). Se reparte en teselas de 240 píxeles a los workers y solo pasa por la red (sin consistencia, límite de celda, enfoque, percepción ni textura). Lo que viene después es como de costumbre: la imagen restaurada se amplía con los ajustes actuales (núcleo, ampliación por etapas, correcciones).
4. **Pesos.** Los pesos para imágenes limpias van bien con las imágenes que se vuelven nítidas al reducirlas. Los de desenfoque y JPEG van bien con las imágenes que siguen blandas aunque se reduzcan (quitan el desenfoque que queda). La entrada de calidad de los pesos de desenfoque y JPEG es la calidad del archivo si es JPEG y, si no, la calidad más alta (98).
5. **Sin reducir.** No se reduce, y la restauración aprendida usa los pesos de desenfoque y JPEG con calidad 98. Es para imágenes que contienen tantos datos como píxeles tienen pero que solo se han desenfocado. Solo se aplica cuando el núcleo es la restauración aprendida y el factor es mayor que 1×. Un archivo JPEG ya usa esos pesos de forma natural, así que equivale a desactivado.
6. **Caché y memoria.** La clave del original preparado incluye `soft` y `softW`. Las mediciones (el indicador de la ampliación por etapas, las mediciones por imagen de 「Automático」) se hacen sobre la imagen reducida, de modo que se conservan hasta 3 imágenes reducidas como lienzos de 8 bits (`SOFT_ITEMS`), y se descartan al cerrar la imagen. Estos lienzos cuentan en el indicador de memoria y en el presupuesto del factor automático ([4.16](#416-presupuesto-de-renderizado)).
7. **1×.** El resultado es la imagen reducida y restaurada de nuevo al tamaño original (vía de restaurar y luego ampliar). Como se conservan los píxeles originales tal cual, la vista 「Parte eliminada」(제거분) y las estadísticas de cambio funcionan como de costumbre. 「Sin reducir」 no hace nada a 1×.
8. **「Automático」.** `autoSoft` mide la imagen (`softMeasure`) y decide con la tabla de reglas (`softDecide`). Solo activa ⅔ y ½, y solo a 2× de ancho y alto. En otros factores no la activa y en la nota solo escribe 「Parece un original blando」(무른 원본으로 보임). Si durante la medición se elige un preajuste o se pasa a otra imagen, se detiene, y entonces deja tal cual el valor fijado a mano. Si se cambia el factor durante la medición, se decide con el factor nuevo.

Al restaurar tras reducir, aunque el núcleo no sea la restauración aprendida, se ven las casillas 「Modelo de restauración aprendida」 y 「Promedio de orientaciones」, y sus valores se usan en la restauración.

---

## 4. Algoritmos y fórmulas

En lo que sigue, $`I`$ es el original (luz lineal, premultiplicado), $`U`$ el resultado y $`s_x, s_y`$ los factores horizontal y vertical.

### 4.1 Espacio de color

```math
\mathrm{lin}(u) =
\begin{cases}
u / 12.92 & u \le 0.04045 \\[2pt]
\left(\dfrac{u + 0.055}{1.055}\right)^{2.4} & \text{en otro caso}
\end{cases}
\qquad
\mathrm{srgb}(v) =
\begin{cases}
12.92\,v & v \le 0.0031308 \\[2pt]
1.055\,v^{1/2.4} - 0.055 & \text{en otro caso}
\end{cases}
```

De 8 bits a luz lineal se usa una tabla de 256 entradas, y de luz lineal a 8 bits una tabla de 8192 entradas (error de cuantización inferior a 1 nivel). El codificador de 16 bits construye su tabla sobre el eje $`\sqrt{v}`$, de modo que se ajusta dentro de 1 nivel incluso en el tramo empinado cercano al negro. Si los 256 niveles de 8 bits se convierten a luz lineal y se devuelven, los 256 niveles quedan intactos ([9.1](#91-invariantes)).

Si hay alfa, el cálculo se hace con los valores premultiplicados $`(\alpha R, \alpha G, \alpha B, \alpha)`$ y, justo antes de codificar, si $`\alpha > 10^{-7}`$ se divide entre $`\alpha`$.

### 4.2 Núcleos de reconstrucción

Se aplican de forma separable (horizontal → vertical), alineando los centros de los píxeles ($`u = (X + 0.5)/s - 0.5`$). Al reducir, el núcleo se estira según el factor para evitar el aliasing.

```math
L_a(x) = \mathrm{sinc}(x)\,\mathrm{sinc}(x/a)\ \ (|x| < a),\qquad
k_{B,C}(x) = \tfrac16
\begin{cases}
(12 - 9B - 6C)|x|^3 + (-18 + 12B + 6C)|x|^2 + (6 - 2B) & |x| < 1 \\
(-B - 6C)|x|^3 + (6B + 30C)|x|^2 + (-12B - 48C)|x| + (8B + 24C) & 1 \le |x| < 2
\end{cases}
```

Lanczos-3 y 4 corresponden a $`a = 3, 4`$; Catmull-Rom a $`(B, C) = (0, 0.5)`$; Mitchell–Netravali a $`(1/3, 1/3)`$. El vecino más próximo replica el original tal cual con factores enteros, de modo que al reducir de nuevo coincide bit a bit con el original. De las opciones de núcleo, DCCI ([4.3](#43-dcci-adaptativa-a-los-bordes)), la restauración de contornos de pixel art ([4.13](#413-restauración-de-contornos-de-pixel-art)) y la restauración aprendida ([4.22](#422-restauración-aprendida-pequeña-red-convolucional)) no son núcleos separables y se describen aparte.

### 4.3 DCCI adaptativa a los bordes

Basada en la interpolación por convolución cúbica direccional de Zhou et al. (2012), amplía 2 veces en cada etapa (alineación por esquinas: salida $`(2i, 2j)`$ = entrada $`(i, j)`$).

**Etapa 1: centro de la celda 2×2.** Se mide la variación en las dos direcciones diagonales en un vecindario 4×4. $`G`$ es el plano guía (luminancia gamma 0–255) y $`n_{\mathrm{off}}`$ el suelo de ruido.

```math
d_1 = \sum_{(p,q) \in \nearrow} |G_p - G_q| + n_{\mathrm{off}},\qquad
d_2 = \sum_{(p,q) \in \searrow} |G_p - G_q| + n_{\mathrm{off}}
```

Cada suma recorre los 9 pares vecinos en la dirección diagonal correspondiente. Los pesos son los siguientes ($`T = 1.15`$).

```math
(w_a, w_b) =
\begin{cases}
(0, 1) & 1 + d_1 > T(1 + d_2) \\
(1, 0) & 1 + d_2 > T(1 + d_1) \\
\left(\dfrac{a}{a+b}, \dfrac{b}{a+b}\right),\ a = \dfrac{1}{1 + d_1^{5}},\ b = \dfrac{1}{1 + d_2^{5}} & \text{en otro caso}
\end{cases}
```

Si la variación en $`\nearrow`$ es grande, el contorno se extiende en la dirección $`\searrow`$, así que se interpola en esa dirección. El valor de cada dirección usa los coeficientes de convolución cúbica $`(-1, 9, 9, -1)/16`$.

```math
p_a = \tfrac{1}{16}\big(9(f_{12} + f_{21}) - (f_{03} + f_{30})\big),\quad
p_b = \tfrac{1}{16}\big(9(f_{11} + f_{22}) - (f_{00} + f_{33})\big),\quad
v = \mathrm{clip}\big(w_a p_a + w_b p_b,\ \min_4 f,\ \max_4 f\big)
```

El `clip` final es un añadido que no está en el trabajo original. Impide que el nuevo valor salga del rango de los 4 vecinos más próximos, de modo que el ringing y los halos no aparecen ya desde esta etapa.

**Etapa 2: píxeles entre horizontales y verticales.** Se aplica el mismo procedimiento en direcciones horizontal y vertical sobre una cuadrícula girada 45°. Los bordes se pliegan por reflexión especular para conservar la paridad.

**Número de etapas.** Se usa una tabla fijada midiendo cada factor (`EDI_PLAN`). Hasta 2×, una etapa con cuadrícula de 2×; por encima, se amplía hasta la cuadrícula de 4× (dos etapas) y luego se ajusta al factor exacto con Catmull-Rom ([8. Optimización](#8-optimización)).

### 4.4 Límite de celda

Se recorta con el rango por canal de la celda del original $`(i..i{+}1,\ j..j{+}1)`$ a la que pertenece la muestra de salida $`U(X, Y)`$.

```math
U(X, Y) \leftarrow \mathrm{clip}\Big(U(X, Y),\ \min_{(p,q) \in \mathrm{cell}} I_{p,q},\ \max_{(p,q) \in \mathrm{cell}} I_{p,q}\Big)
```

La ampliación por vecino más próximo siempre está dentro de este rango, así que existe solución. Los mínimos y máximos de cada celda se calculan una sola vez por plano de canal (caché `cellRange`).

### 4.5 Corrección de consistencia con el original

Si $`D`$ es la operación que reduce el resultado por promedio de área, el objetivo es $`D(U) = I`$. A la estimación inicial $`U_0`$ se le suman unos coeficientes $`c`$ a resolución original, desplegados con la interpolación bilineal $`P`$.

```math
U = U_0 + P(c),\qquad D(U_0 + P c) = I \;\Longrightarrow\; K c = I - D(U_0),\quad K = D P
```

Como $`D`$ y $`P`$ son separables por ejes, $`K = K_x \otimes K_y`$, y la $`K`$ de cada eje es una matriz tridiagonal. Por tanto, $`c`$ se resuelve exactamente a resolución original con el algoritmo de Thomas. Los coeficientes de cada eje se construyen a partir de la huella en el original de cada píxel de salida (incluidos los solapamientos fraccionarios). La atenuación de la matriz inversa es de unas 0.17 veces por píxel, así que la influencia más allá de 7 píxeles es inferior a $`0.17^7 \approx 4 \times 10^{-6}`$. Por eso resolver cada tesela con un margen de 7 píxeles da lo mismo que resolver el conjunto de una vez.

### 4.6 Proyección alterna

La condición de consistencia $`\{U : D U = I\}`$ es un conjunto afín y el límite de celda $`\{U : m \le U \le M\}`$ es un conjunto caja. Ambos son convexos, así que proyectar alternativamente sobre ellos acerca el resultado a su intersección.

```math
U^{(k+1)} = \Pi_{\mathrm{box}}\Big(\Pi_{\mathrm{affine}}\big(U^{(k)}\big)\Big),\qquad k = 0, 1
```

Upscaly proyecta dos veces (si el límite de celda está desactivado, una sola vez la consistencia). La proyección de consistencia no es una proyección ortogonal estricta sino una corrección en la dirección de $`P`$, y como la última proyección es el límite de celda, la promesa de no crear extremos nuevos se cumple siempre.

### 4.7 Deconvolución de Richardson–Lucy

El desenfoque se modela como una gaussiana $`h`$ de desviación típica $`\sigma`$, y la estimación $`e`$ se actualiza de forma multiplicativa a partir de la observación $`o`$.

```math
e^{(t+1)} = e^{(t)} \cdot \left( h \ast \mathrm{clip}\!\left(\frac{o}{h \ast e^{(t)}}\right) \right)
```

El cociente se recorta para que no diverja. La actualización multiplicativa conserva los múltiplos constantes, de modo que si se aplica el mismo número de iteraciones al color premultiplicado y al alfa, la relación color/alfa se mantiene en las zonas del mismo color.

### 4.8 Limpieza de ruido (filtro bilateral)

Se aplica por separado en horizontal y en vertical, y los pesos por diferencia de brillo se toman de una tabla de 1025 entradas para evitar llamadas a la función exponencial.

```math
\hat I_p = \frac{\sum_q w_s(\|p - q\|)\, w_r(|G_p - G_q|)\, I_q}{\sum_q w_s(\|p - q\|)\, w_r(|G_p - G_q|)}
```

$`G`$ es el brillo aproximado en gamma. El plano alfa también se promedia con los mismos pesos.

### 4.9 Restauración DCT de precisión

**Modelo de ruido.** Para cada canal (Y, Cb, Cr), el ruido se representa con la varianza por frecuencia de la DCT 8×8, $`S_c[k]`$, y una ganancia por tramo de brillo, $`g_c(I)`$.

1. Se seleccionan repetidamente bloques con poca energía de alta frecuencia ($`u + v \ge 6`$) y se obtiene la forma del espectro con la media por frecuencia. La energía de la textura se concentra en las bajas frecuencias, así que para la selección y la ganancia solo se usan las altas.
2. Para la luminancia se pone un límite superior con el suelo de ruido PCA: la media de los 3 menores valores propios de la covarianza de 63 dimensiones de los bloques de textura débil. La textura solo se extiende en unas pocas direcciones, mientras que el ruido se extiende en las 63, así que se evita confundir textura con ruido y borrarla. El número finito de muestras se corrige con la cota inferior de Marchenko–Pastur $`\gamma = \sqrt{n / n_{\mathrm{sel}}}`$.
3. En caso de duda, se sesga hacia la subestimación (la que conserva los detalles). Una imagen limpia en la que solo queda el ruido de cuantización de 8 bits ($`1/12`$) se considera prácticamente 0.

**Eliminación del ruido.** Es una estructura de dos etapas sobre una DCT 8×8 deslizante, como BM3D sin la búsqueda de bloques. A partir del brillo medio del bloque $`\bar I`$, la varianza del ruido de cada coeficiente se fija en $`\sigma_k^2 = S[k]\, g(\bar I)\, \lambda^2`$ ($`\lambda`$ es la intensidad). $`F_k`$ son los coeficientes del bloque de entrada y $`B_k`$ los coeficientes del mismo bloque en la imagen resultante de la etapa 1.

```math
\text{Etapa 1: } \hat F_k = F_k \cdot \mathbf{1}\big[\,F_k^2 \ge \tau^2 \sigma_k^2\,\big],\qquad
\text{Etapa 2: } \tilde F_k = F_k \cdot W_k,\quad W_k = \frac{B_k^2}{B_k^2 + \sigma_k^2}
```

Los bloques solapados se combinan con una ventana de Kaiser ($`\beta = 2`$) y, como en BM3D, con un peso por bloque de $`1/(1 + n_{\mathrm{nz}})`$ en la etapa 1 y de $`1/\sum_k W_k^2 \sigma_k^2`$ en la etapa 2 ($`n_{\mathrm{nz}}`$ es el número de coeficientes que quedan). La cuadrícula de bloques se fija a coordenadas globales, así que no hay costuras entre teselas.

**Proyección sobre el intervalo de cuantización JPEG (QCS).** Si es JPEG, la varianza del ruido de cuantización se suma al modelo de ruido usando la tabla de cuantización del archivo $`q_k`$, y los coeficientes DCT de la luminancia se devuelven al intervalo alrededor del valor cuantizado observado. Los datos entrópicos no se descodifican, así que los coeficientes observados se obtienen redondeando con la tabla de cuantización los valores $`G_k`$ de la DCT de la imagen decodificada alineada con la cuadrícula 8×8 del archivo.

```math
c_k = q_k \cdot \mathrm{round}\!\left(\frac{G_k - \ell_k}{q_k}\right) + \ell_k,\qquad
F_k \leftarrow \mathrm{clip}\big(F_k,\ c_k - \Delta_k,\ c_k + \Delta_k\big),\qquad
\Delta_k = \tfrac12 \rho_k q_k + \delta_k
```

$`\ell_k`$ es el desplazamiento de nivel de 128, presente solo en DC. Para los coeficientes AC registrados con un valor distinto de 0, salvo los de frecuencia más baja ($`u + v \ge 2`$, la textura real que dejó el codificador), el intervalo se estrecha con $`\rho_k = \rho`$ (por defecto 0.5) para conservar la intensidad de la textura; para los coeficientes 0, DC y los de frecuencia más baja (origen de los bloques y el ringing) se usa el intervalo completo con $`\rho_k = 1`$ para borrar los artefactos. $`\delta_k = 2.5\sigma_k`$ (solo AC) es el margen para eliminar el ruido cuando la imagen se comprimió con ruido. (Eliminación de ruido → proyección) se repite dos veces, y en la segunda la varianza del ruido de cuantización se reduce a la mitad.

**Color.** Los planos de color se limpian del mismo modo y después, con un filtro guiado, los límites de color que el submuestreo de color (como 4:2:0) ha difuminado se ajustan a los contornos de la luminancia restaurada (localmente, color $`= a \cdot`$ luminancia $`+ b`$).

**Recuperación de detalles.** Si no es JPEG, cuando la energía local de lo eliminado $`v`$ supera la cantidad explicable por el modelo de ruido $`\tau \sigma^2`$, se devuelve la proporción de ese exceso.

```math
\hat I \leftarrow \hat I + \mu \left(1 - \frac{\tau \sigma^2}{v}\right)(I - \hat I)\qquad (v > \tau \sigma^2)
```

### 4.10 Máscara de enfoque (supresión de halos)

Se calculan el detalle $`d = I - G_\sigma \ast I`$ y la amplitud local $`A = G_{2\sigma} \ast |d|`$, y se tratan en este orden.

```math
d \leftarrow d \cdot \frac{d^2}{d^2 + t^2}\ \ (\text{protección de zonas planas}),\qquad
d \leftarrow a\, d,\qquad
d \leftarrow \frac{d}{1 + |d| / (o A + 10^{-4})}\ \ (\text{tolerancia de halo})
```

$`a`$ es la intensidad, $`t`$ la protección de zonas planas y $`o`$ la tolerancia de halo. La última expresión es un limitador de rodilla suave, de modo que en los contornos grandes la sobreoscilación no supera $`o`$ veces la amplitud local. Con radio 0, el radio se fija automáticamente según el factor.

### 4.11 Suavizado direccional (eliminación de escalones)

En el original se calcula el tensor de estructura $`J = G \ast (\nabla Y \nabla Y^{\top})`$; el vector propio del valor propio menor se toma como dirección tangente $`\mathbf t`$, y con el valor propio mayor $`\lambda_1`$ se fija la intensidad $`w = \min(1, \lambda_1 / 0.0016)`$. En la imagen ampliada se promedia solo en la dirección tangente.

```math
\bar U = 0.34\,U(\mathbf x) + 0.22\,\big(U(\mathbf x + \ell \mathbf t) + U(\mathbf x - \ell \mathbf t)\big) + 0.11\,\big(U(\mathbf x + 2\ell \mathbf t) + U(\mathbf x - 2\ell \mathbf t)\big),\qquad
U \leftarrow U + w\,\kappa\,(\bar U - U)
```

El periodo de los escalones es igual al factor, así que el paso $`\ell`$ se fija en 0.8 veces el factor (1–8). Una sola pasada no basta, así que se repite de 1 a 4 veces en proporción a la intensidad. Con cada repetición la oscilación disminuye multiplicativamente y la anchura de la transición no cambia. El campo de direcciones se busca en coordenadas globales, así que da el mismo valor también en los límites de las teselas.

### 4.12 Redibujado de contornos (distancia con signo)

Si los píxeles de una ventana 5×5 del original caen sobre el segmento entre el color oscuro y el claro $`(\mathrm{lo}, \mathrm{hi})`$ y el cambio se produce en 1–2 píxeles, se considera un contorno. La imagen ampliada se convierte en la posición $`t \in [0, 1]`$ sobre el segmento y se redibuja una rampa de 1 píxel de anchura con la distancia con signo hasta la isolínea 0.5.

```math
t' = \mathrm{clip}\!\left(0.5 + \frac{t - 0.5}{|\nabla t|},\ 0,\ 1\right),\qquad
U \leftarrow U + \gamma\,w_{\mathrm{fit}}\big(\mathrm{lo} + t'(\mathrm{hi} - \mathrm{lo}) - U\big)
```

$`|\nabla t|`$ es el gradiente por píxel de salida. En el cálculo real, el objetivo es $`U + (t' - t)(\mathrm{hi} - \mathrm{lo})`$ recortado a $`[\mathrm{lo}, \mathrm{hi}]`$, y el peso de mezcla $`\gamma\,w_{\mathrm{fit}}`$ es un peso construido a resolución original a partir de la intensidad del redibujado y del grado de ajuste (cuánto se aparta del segmento el 3×3 central), desplegado de forma bilineal. El redibujado sobre la isolínea del 50 % solo conserva el área (densidad) en líneas de más de 1 píxel de anchura, así que las líneas finas cuya anchura, medida por la densidad integrada transversalmente a la línea, ronda 1 píxel no se tocan, para evitar que se ondulen.

### 4.13 Restauración de contornos de pixel art

La forma la determina el campo DCCI (los escalones a 45° y 2:1 se convierten en rectas), y el color se fija al más cercano al valor del campo entre los 4 colores originales de la celda 2×2 del original a la que pertenece cada submuestra. Para cada píxel de salida se promedian 4×4 submuestras y solo se suavizan (antialiasing) los contornos, de modo que los colores nuevos solo aparecen en el límite de los contornos. Si los 4 colores de la celda son iguales, se salta por una vía rápida.

### 4.14 Consenso del balance de blancos

「Color automático」 excluye de la imagen de análisis (luz lineal) los píxeles saturados (0.95 o más) y casi negros (0.004 o menos), y obtiene el color de la fuente de luz con tres estimadores.

```math
e^{\mathrm{sog}}_c = \Big(\tfrac1n \sum f_c^{6}\Big)^{1/6},\qquad
e^{\mathrm{ge}}_c = \Big(\tfrac1n \sum |\nabla (G \ast f_c)|^{6}\Big)^{1/6},\qquad
e^{\mathrm{wp}}_c = Q_{0.99}(f_c)
```

Son Shades of Gray (media), Gray Edge (bordes) y White Patch (zonas claras, percentil 99). $`G`$ es un suavizado $`[1,4,6,4,1]/16`$. La intensidad $`a`$ se fija con el ángulo $`\theta`$ que forma cada estimación con el neutro $`(1,1,1)`$.

```math
a =
\begin{cases}
0 & \theta_{\min} < 3^\circ \ \text{o}\ \theta_{\min} > 28^\circ \ \text{o}\ \theta_{\max} - \theta_{\min} > 10^\circ \\[2pt]
\min\!\big(1,\ \theta_{\min} / \theta_{\mathrm{sog}}\big) \cdot h,\quad h = \begin{cases} \tfrac12 & \theta_{\mathrm{wp}} < 0.8\,\theta_{\mathrm{sog}} \\ 1 & \text{en otro caso} \end{cases} & \text{en otro caso}
\end{cases}
```

Las tres condiciones son, por orden: sin sesgo, color propio de la escena difícil de atribuir a la iluminación, e iluminación mixta. Si las zonas claras están menos teñidas que la media, se considera que el color del sujeto ha arrastrado la media y solo se corrige la mitad. La intensidad se redondea en pasos de 0.05. Al procesar, la ganancia de cada canal se obtiene de un máximo de 150 000 píxeles, excluidos los semitransparentes (alfa inferior a 0.5), los saturados y los casi negros; se normaliza para mantener la luminancia global ($`0.2126R + 0.7152G + 0.0722B`$), se mezcla con $`1 + (g - 1)a`$ y se recorta a 0.55–1.8.

### 4.15 Clasificador de 9 clases

Se aplica una regresión logística multinomial a $`\mathbf z`$, las características de 27 dimensiones $`\mathbf x`$ estandarizadas con la media y la desviación típica del entrenamiento.

```math
P(k \mid \mathbf x) = \frac{\exp(\mathbf w_k^{\top} \mathbf z + b_k)}{\sum_j \exp(\mathbf w_j^{\top} \mathbf z + b_j)}
```

Como el número de muestras varía por clase, se usan pesos de equilibrio de clases, y la entropía cruzada con regularización L2 se minimizó con L-BFGS-B. Las características afectadas por la calidad JPEG (bloques de un solo color, bloques sin ruido, suelo de ruido, bloques lisos) se multiplican por la fiabilidad de la calidad $`r = \mathrm{clip}((q - 50)/40,\ 0.05,\ 1)`$. Los motivos de la decisión son las contribuciones por característica $`z_j (w_{k_1 j} - w_{k_2 j})`$ a la diferencia de logits entre el primero $`k_1`$ y el segundo $`k_2`$, ordenadas de mayor a menor.

En v1.4.0 la decisión de 9 clases sigue siendo la de este clasificador. Con las mismas 27 características hay aparte un clasificador que da 12 subclases y el grupo de pesos, y su resultado no se usa para la decisión de 9 clases ([4.26](#426-clasificador-de-12-subclases-y-grupos)).

### 4.16 Presupuesto de renderizado

Con factor $`L`$, número de píxeles del original $`n_0`$ y número de píxeles del resultado $`N`$, la memoria máxima de cada etapa se estima así (en bytes).

```math
\begin{aligned}
M_{\mathrm{prep}} &= \max\big(32\,n_0,\ \ 4 c\, n_0 + 32\, n_0 s_k^2\big) && \text{preparación del original, etapas intermedias de la ampliación por etapas} \\
M_{\mathrm{cnn}} &= n_w \left(\frac{T}{\min(L, 4)} + 48\right)^2 \big(400 + 210\,[n_d > 1]\big)\big(1 + 0.25\,[c = 4]\big) && \text{planos de trabajo de la restauración aprendida (0 con otros núcleos)} \\
M_{\mathrm{fixed}} &= M_{\mathrm{other}} + M_{\mathrm{src}}^{1} + M_{\mathrm{keep}} + n_w (T + 64 + 2t + 2p)^2 \big(48 + 24[t > 0] + [p > 0]\,(32 + 16[c = 4] + 32[\text{restauración aprendida}])\big) + M_{\mathrm{cnn}} + 1.5\,W \max(4T, 1024) + 1.1\,\rho\, c\, b\, N && \text{otros originales y originales preparados, planos retenidos, teselas de workers, restauración aprendida, banda de guardado, PNG comprimido} \\
\text{garantizado} &\iff M_{\mathrm{other}} + M_{\mathrm{src}}^{2} + M_{\mathrm{prep}} \le 0.8B \ \wedge\ 0.8B - M_{\mathrm{fixed}} \ge 4 \min\big(N, \max(4 \times 10^6, 2WT)\big)
\end{aligned}
```

$`c`$ es el número de canales, $`s_k`$ el factor intermedio de la ampliación por etapas, $`n_w`$ el número de workers, $`T`$ el tamaño de tesela, $`t`$ el margen de resultado de la restauración de textura (0 si está desactivada), $`W`$ el ancho del resultado y $`B`$ el presupuesto de memoria. $`M_{\mathrm{src}}^{2}`$ son todos los demás originales preparados que quedan en la caché (mientras se prepara uno nuevo quedan ambos), y $`M_{\mathrm{src}}^{1}`$ el más reciente de ellos (al meter el nuevo solo queda uno).

Si el núcleo es la restauración aprendida, se cuentan además, por cada worker, los planos de trabajo de la red $`M_{\mathrm{cnn}}`$ ([4.22](#422-restauración-aprendida-pequeña-red-convolucional)). El lado del fragmento del original que la red ve en una tesela se toma como $`T / \min(L, 4) + 48`$ píxeles (48 son 24 píxeles de entorno por cada lado). Los 400 B por píxel del original son dos juegos de planos de características de 48 canales (48 × 4 B × 2) más la parte de la entrada y del resultado. Con promedio de orientaciones (número de orientaciones $`n_d > 1`$, [4.23](#423-promedio-de-orientaciones)) hacen falta además la entrada volteada y el plano donde se va sumando, y se cuentan 610 B. Si hay alfa ($`c = 4`$) se cuenta 1.25 veces. Si se usa la restauración aprendida en 「Percepción」, se suman 32 B a los bytes por píxel de las teselas de workers, por los planos de doble precisión de la eliminación de la cuadrícula de celdas ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas)) (el término $`32[\text{restauración aprendida}]`$ de la fórmula de arriba).

$`b`$ son los bytes por canal (1 en 8 bits, 2 en 16 bits) y $`\rho`$ la tasa de compresión máxima del PNG guardado. Se midió con el codificador de la aplicación ampliando las 47 imágenes de `data/big` a 1.1, 1.25, 1.5, 2, 3 y 4×. Desde 2× se midieron tanto el caso con solo preajustes como el caso que además usa los valores explorados de restauración a gran escala de 「Automático」 (`AUTO_BIG`), y se toma el mayor; por debajo de 2× no se usan los valores explorados, así que solo preajustes. El resultado de la restauración aprendida no se mide aparte y se usa el mismo valor (`research/budget/png_ratio.js`, `research/results/png_ratio.json`). Se usa el mayor valor de los dos factores medidos entre los que queda el factor del resultado (desde 4×, el valor de 4×). El factor por superficie de 1.25× equivale a 1.12× en ancho y alto, dentro del rango medido, y por debajo de 1.1× se cuenta con el tamaño sin comprimir. $`p`$ es el margen de resultado de 「Percepción」 (los dos desenfoques y el mínimo/máximo del entorno), y vale 0 en 「Precisión」 o cuando la intensidad de percepción es 0 %. Al añadir el procesamiento de 「Percepción」 se cuentan 32 B más por píxel de las teselas de workers, y 16 B más si hay alfa ($`c = 4`$). La razón de compresión también se midió en 「Percepción」 (intensidad hasta 150 %, textura desactivada y activada), y se usa el mayor valor de los dos objetivos (`research/results/png_ratio_pop.json`).

| Factor | 8 bits, textura desactivada | 8 bits, textura activada | 16 bits, textura desactivada | 16 bits, textura activada |
|---|---|---|---|---|
| 1.1× | 0.721 | 0.767 | 0.928 | 0.933 |
| 1.25× | 0.686 | 0.766 | 0.913 | 0.928 |
| 1.5× | 0.650 | 0.760 | 0.898 | 0.926 |
| 2× | 0.688 | 0.790 | 0.876 | 0.933 |
| 3× | 0.615 | 0.751 | 0.842 | 0.931 |
| 4× o más | 0.562 | 0.731 | 0.817 | 0.934 |

En 8 bits son valores con el tramado activado, y con textura activada se toma el mayor de 25 % y 100 %. El último término es la caché de dos filas de teselas (mínimo 4 megapíxeles) que necesita el guardado. El presupuesto de memoria $`B`$ es el 15 % de `navigator.deviceMemory` (400–1500 MB); si no existe, el 50 % del límite del heap de JS (máximo 1500 MB); y si tampoco, 600 MB. En móviles es el 12 % (máximo 400 MB; si no existe, 180 MB).

### 4.17 Tramado de 8 bits

Al valor sRGB continuo justo antes de redondear, $`s = 255\,\mathrm{srgb}(v)`$, se le suma un ruido de gradiente entrelazado (IGN, Jimenez 2014) determinado solo por las coordenadas del resultado $`(X, Y)`$.

```math
\nu(X, Y) = \mathrm{frac}\!\big(52.9829189 \cdot \mathrm{frac}(0.06711056\,X + 0.00583715\,Y)\big) - \tfrac12,\qquad
b = \big\lfloor s + \tfrac12 + 0.98\,\nu \big\rfloor
```

Con una amplitud de ±0.49 niveles, los valores con $`|s - k| < 0.01`$ (código exacto $`k`$) siguen dando $`k`$. El valor sRGB continuo se obtiene interpolando la tabla sobre el eje $`\sqrt v`$ del codificador de 16 bits, con un error de interpolación máximo de 0.002 niveles. Se usa la misma $`\nu`$ en los tres canales, y el alfa no se trama.

### 4.18 Restauración de textura

A partir del brillo aproximado en gamma del original (luz lineal, premultiplicado) $`Y = \sqrt{\ell}`$, $`\ell = 0.2126R + 0.7152G + 0.0722B`$, se miden la intensidad local de la segunda banda más fina y el enmascaramiento por contornos.

```math
a = \mathrm{erode}_{5\times5}\!\left(\sqrt{G_{1.5} \ast (G_1 \ast Y - G_2 \ast Y)^2}\right),\qquad
m = \big(1 - c^2\big)^2,\quad c = \frac{\sqrt{(J_{xx} - J_{yy})^2 + 4J_{xy}^2}}{J_{xx} + J_{yy}}
```

$`G_\sigma`$ es una gaussiana, $`J = G_{1.5} \ast (\nabla Y \nabla Y^{\top})`$ el tensor de estructura y $`c`$ la coherencia direccional. El mínimo 5×5 (erosión) borra la intensidad de las estructuras fuertes y estrechas, como contornos, líneas finas y esquinas, y deja solo la textura ampliamente extendida. $`m`$ se acerca a 0 en los contornos que se extienden en una sola dirección.

A la resolución del resultado (factor $`L`$) se genera un ruido de varianza unitaria que conserva solo la banda por encima de la frecuencia de Nyquist del original. $`h(X,Y,s)`$ es un hash entero convertido a [0, 1).

```math
n = \sqrt3\Big(\textstyle\sum_{s=1}^{4} h(X, Y, s) - 2\Big),\qquad
\eta = \frac{n - G_{0.375L} \ast n}{\sqrt{1 - 2k_0^2 + (\sum_i k_i^2)^2}}
```

$`k_i`$ es el núcleo gaussiano unidimensional, y el denominador fija exactamente en 1 la varianza de esta diferencia. $`\sigma = 0.375L`$ es el valor cuya respuesta cae a la mitad en la frecuencia de Nyquist del original. Con la varianza objetivo y la varianza de la misma banda que ya tiene el resultado, solo se añade la parte que falta.

```math
T = \big(\alpha\, C\, \sqrt{\log_2 L}\; a\, m\big)^2,\qquad
E = G_{0.5L} \ast \big(Y_U - G_{0.375L} \ast Y_U\big)^2,\qquad
\Delta = \mathrm{clip}\!\big(\sqrt{\max(0, T - E)}\;\eta,\ \pm 0.4\,Y_U\big)
```

$`\alpha`$ es el control deslizante de intensidad, $`C = 6.256`$ una constante ajustada por medición ([9.8](#98-restauración-de-textura)) y $`Y_U`$ el brillo aproximado en gamma del resultado. Por último, los tres canales (premultiplicados) se multiplican por la misma relación $`f = \big((Y_U + \Delta)/Y_U\big)^2`$, de modo que el tono y el alfa no cambian. Al aclarar ($`f > 1`$), se reduce a $`f \le \max\!\big(1,\ \min(1, A) / \max(R, G, B)\big)`$ para que el canal mayor no supere su límite (el alfa, o 1 si es opaco). Si no, en colores claros y muy saturados solo se recorta un canal y el tono cambia (por ejemplo, 250·127·73 pasaba a 255·130·76; corregido en v1.1.1). El ruido, las estadísticas del original y la ventana de energía del resultado se determinan todos en coordenadas globales, y se calcula el margen adicional correspondiente, así que el resultado es el mismo con independencia de las teselas.

### 4.19 Detección de gama y perfil Display P3

La matriz de primarios del perfil ICC $`(\mathbf r, \mathbf g, \mathbf b)`$ (XYZ referido a D50) se compara con la de sRGB; si alguna componente difiere en más de 0.02, se considera de gama amplia. Los perfiles LUT sin matriz se juzgan por su cadena de descripción (P3, Adobe, 2020, ProPhoto). En el cICP de PNG y el nclx de AVIF, se considera amplia si el número de primarios no es 1 (BT.709 = sRGB) ni 2 (no especificado). En AVIF y HEIF se leen `pitm` (elemento principal) de la caja `meta` y, dentro de `iprp`, `ipma` (elemento ↔ número de propiedad) e `ipco` (propiedades), y solo se tiene en cuenta el `colr` asociado a la imagen principal. Aunque delante haya un `colr` de una miniatura o de una imagen auxiliar, se usa el de la imagen principal. Si no se puede leer esta estructura, se usa el primer `colr` que aparezca.

El perfil Display P3 que se adjunta al guardar lo genera la propia aplicación (ICC v4.3, 532 bytes). Los primarios son la matriz RGB→XYZ obtenida a partir de las coordenadas cromáticas de P3 (0.680, 0.320), (0.265, 0.690), (0.150, 0.060) y el blanco D65, adaptada a D50 con la transformación de Bradford.

```math
\mathbf r = (0.515119,\ 0.241189,\ -0.001050),\quad
\mathbf g = (0.291978,\ 0.692244,\ 0.041879),\quad
\mathbf b = (0.157103,\ 0.066567,\ 0.784071)
```

La curva es la misma curva paramétrica que sRGB (tipo 3: $`\gamma = 2.4`$, $`a = 1/1.055`$, $`b = 0.055/1.055`$, $`c = 1/12.92`$, $`d = 0.04045`$). Estos valores coinciden con los primarios del perfil Display P3 de Apple con una diferencia inferior a $`10^{-5}`$.

### 4.20 Métricas

```math
\mathrm{PSNR} = 10 \log_{10} \frac{255^2}{\frac{1}{3n}\sum (U - I_{\mathrm{gt}})^2},\qquad
E_{\mathrm{dir}} = \frac{\sum_p m_p\, \arccos\!\big(|\hat{\mathbf g}^{U}_p \cdot \hat{\mathbf g}^{\mathrm{gt}}_p|\big)}{\sum_p m_p}\quad (m_p \ge 80)
```

$`E_{\mathrm{dir}}`$ es el error de dirección de los bordes. En los bordes fuertes del original (magnitud de Sobel de 80 o más, un salto de unos 20 niveles), se promedia, ponderado por la intensidad del borde, el ángulo en que difieren las direcciones del gradiente del resultado y del original. Cuando aparecen escalones, la dirección del gradiente se inclina hacia los ejes y el error crece. SSIM sigue la definición de Wang et al. (2004).

### 4.21 Nitidez percibida

En el modo 「Percepción」 se suman dos bandas a la luminancia del resultado $`Y`$ ($`\sqrt{\ell}`$ en luz lineal, $`\ell`$ con valores gamma; $`\ell`$ es la luminancia de los canales recortados entre 0 y el tope). $`L`$ es el factor, $`G_\sigma`$ una gaussiana (aproximación de tres cajas) y $`a`$ la intensidad de percepción.

```math
d_1 = Y - G_{0.5L}Y,\qquad d_2 = G_{0.5L}Y - G_{2L}Y,\qquad
\tilde d = d\,\frac{d^2}{d^2+\tau^2}\quad(\tau = 0.004)
```

```math
\Delta = a\Big(k_1\,\tilde d_1 + k_2\,\frac{\tilde d_2}{1+|\tilde d_2|/c_2}\Big),\qquad
Y' = Y + \Delta\,\frac{h}{h+|\Delta|},\qquad
h = \begin{cases}\max_{\mathcal N}Y - Y & \Delta>0\\ Y-\min_{\mathcal N}Y & \Delta\le 0\end{cases}
```

$`d_1`$ es la pendiente de los contornos cerca de la frecuencia de Nyquist del original y $`d_2`$ el contraste local a la escala de 1–4 píxeles de origen. $`\tilde d`$ es un umbral de la misma forma que la máscara de enfoque: las amplitudes pequeñas, como el ruido y las huellas de JPEG, apenas se suben. El contraste local se sube menos cuanto mayor es su amplitud ($`c_2 = 0.05`$): el contraste ya marcado queda igual y el enterrado aflora. $`\mathcal N`$ es un entorno cuadrado de radio $`\mathrm{round}(0.75L)`$ (solo dentro de la imagen) y $`h`$ el margen que queda hasta el mínimo o el máximo del entorno. $`\Delta\,h/(h+|\Delta|)`$ solo se acerca suavemente a ese margen sin cruzarlo, así que no aparecen nuevos extremos (halos), y como los valores no se pegan al límite, las superficies no se apelmazan (no hay posterización). Una primera versión recortaba exactamente al rango del entorno; las superficies se apelmazaban y parecía una pintura al óleo, por lo que se cambió. La nueva luminancia se aplica como una razón $`s = Y'/Y`$ ($`s^2`$ en luz lineal) multiplicada por igual en los tres canales de color premultiplicados, de modo que se conservan el tono, el gris y el alfa; al aclarar, la razón se reduce para que el canal mayor no supere el tope (el mismo tratamiento que la restauración de textura). Con canal alfa, la luminancia se mide sobre el color sin premultiplicar, los desenfoques son medias ponderadas por la opacidad y los píxeles casi transparentes (alfa por debajo del 2 %) quedan fuera del mínimo/máximo del entorno, de modo que un borde donde solo cambia la opacidad, con el mismo color, no recibe ningún reborde.

$`k_1 = 0.5`$ y $`k_2 = 1.5`$ se eligieron con las imágenes de exploración. Se midieron las 16 combinaciones $`k_1 \in \{0.5, 1, 2, 3\}`$ × $`k_2 \in \{0, 0.5, 1, 1.5\}`$ en 22 imágenes × 3 condiciones (4× limpia, 4× degradada, 8× degradada; 66 casos), comparando la mediana del error logarítmico $`|\ln A| + |\ln C|`$ de la pendiente de contorno $`A`$ y el contraste local $`C`$ frente a la referencia. $`A`$ es la razón de pendientes medidas en los contornos de la referencia (10 % de mayor pendiente) tras desenfocar ambas con $`\sigma = 0.5L`$; $`C`$ es la razón de RMS de la banda $`G_{0.5L}-G_{2L}`$. Las 16 tuvieron un error menor que 「Precisión」 (0.418), entre 0.343 y 0.410; de ellas se eligió la que menos halo y ruido en zonas planas añade (error 0.357, halo +0.20 niveles, ruido en zonas planas ×1.14, SSIM +0.004). Los resultados están en `research/results/pop_grid.json`.

El rango de la intensidad de percepción $`a`$ es 0–1.5 (0–150 % en pantalla). Con $`a = 0`$ no se añade este procesamiento, así que el resultado es igual que en 「Precisión」. Los preajustes no cambian $`a`$. 「Automático」 solo ajusta $`a`$ al valor fijado en la evaluación perceptiva (`AUTO_POP`) cuando el objetivo es 「Percepción」 y ha elegido la restauración aprendida ([4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)).

### 4.22 Restauración aprendida (pequeña red convolucional)

Si el núcleo es la restauración aprendida, en el lugar de la interpolación se pone el resultado de una pequeña red convolucional. La red trabaja a la resolución original y solo amplía en la última capa (Dong et al. 2016, Shi et al. 2016). La entrada $`x`$ son los 3 canales de valores sRGB del original, y los pesos para JPEG reciben además, como cuarto canal, el plano de calidad $`(q - 50)/50`$ ($`q`$ es la calidad JPEG estimada del archivo, recortada al rango aprendido, 55–98). Tras pasar seis veces por una convolución 3×3 y PReLU (He et al. 2015) se obtienen características de 48 canales, y la última convolución 3×3 da $`3s^2`$ canales. $`s`$ es el factor de la red (2 o 4).

```math
h^{(0)} = x,\qquad
h^{(l+1)} = \mathrm{PReLU}\big(W^{(l)} \ast h^{(l)} + b^{(l)}\big)\ \ (l = 0, \ldots, 5),\qquad
y = W^{(6)} \ast h^{(6)} + b^{(6)},\qquad
\mathrm{PReLU}(v_k) =
\begin{cases}
v_k & v_k > 0 \\
a_k v_k & \text{en otro caso}
\end{cases}
```

$`W^{(l)}`$ son los pesos de la convolución 3×3, $`b^{(l)}`$ el sesgo y $`a_k`$ la pendiente del lado negativo, que se aprende por canal. Los canales de la última capa se despliegan en las $`s \times s`$ posiciones de dentro de la celda (el recuadro que ocupa un píxel del original) (reordenación de píxeles, Shi et al. 2016) y se les suma la entrada ampliada por vecino más próximo.

```math
U_c(sX + i,\ sY + j) = x_c(X, Y) + y_{c s^2 + j s + i}(X, Y),\qquad 0 \le i, j < s,\quad c \in \{0, 1, 2\}
```

$`i`$ es la posición horizontal dentro de la celda y $`j`$ la vertical. La red solo aprende la diferencia que hay que sumar a la imagen que replica la entrada tal cual. Los valores se tratan en el dominio sRGB: los valores del espacio de trabajo (lineales si es luz lineal) se convierten a sRGB para entrar, y el resultado se recorta a [0, 1] y se devuelve a valores del espacio de trabajo. Como hay siete capas de convolución, el campo receptivo es $`R = 7`$. Cada píxel del resultado depende solo de los $`15 \times 15`$ píxeles del original que rodean su celda. El modelo de 4× para imágenes limpias tiene 126,336 pesos (505 KB en float32), y el de 2×, cuya última capa es más pequeña, 110,748. Los de JPEG tienen 432 más por el plano de calidad (`research/results/cnn`).

**Orden de cálculo.** El valor de un canal de salida parte del sesgo y recorre los taps en el orden vertical → horizontal → canal de entrada, haciendo en cada tap una multiplicación float32 y una suma float32. No se usa la multiplicación-suma fusionada. La versión WebAssembly SIMD (`research/wasm/conv.c`) solo agrupa cuatro canales de salida en un vector, y el orden de las sumas de cada canal es el mismo. Por eso coincide bit a bit con la versión JS, y los resultados de los workers, del hilo principal y del guardado son iguales. En los entornos que no pueden usar WebAssembly el resultado es el mismo, solo que más lento ([9.1](#91-invariantes)).

**Bordes.** En el borde de la imagen se replican los píxeles del borde $`R`$ píxeles hacia fuera y se hace una convolución sin relleno. En cada capa se pierde 1 píxel por cada lado y queda justo el tamaño necesario. Se calcule en la tesela que se calcule, el mismo píxel ve la misma entrada, así que las costuras entre teselas son 0.

**Entrenamiento.** Se entrena en el dominio sRGB con la pérdida Charbonnier (Charbonnier et al. 1994; media de $`\sqrt{d^2 + 10^{-6}}`$, donde $`d`$ es la diferencia con la respuesta correcta), y en el último 15 % se pasa a la pérdida L2. La entrada se crea de dos formas. La de imágenes limpias (c) es la respuesta correcta reducida con el promedio de área en luz lineal. La de JPEG (q) pasa, después del promedio de área, por un desenfoque ($`\sigma`$ 0–0.9) y una compresión JPEG (calidad 55–98), y esa calidad se pasa también como plano de calidad. Solo se usó material CC0 y de dominio público, y el 12 % de los originales se apartó para validación ([9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)).

**Elección del modelo.** La clave de un juego de pesos (modelo) es grupo de pesos (g general · text · vector · manga) + factor de la red (2 · 4) + entrada (c · q). En v1.4.0 van incluidos cuatro juegos de pesos generales (g2c · g2q · g4c · g4q). La elección tiene tres pasos (`cnnKeyFor`). Primero se eligen los pesos que corresponden a la entrada (q si el archivo es JPEG, c si no), porque los pesos para imágenes limpias, usados con entrada JPEG, toman los artefactos de compresión por detalle y los realzan ([9.12](#912-restauración-aprendida-decisiones-de-diseño)). Después se elige la red más pequeña cuyo factor sea igual o mayor que el objetivo (por encima de 4×, la red de 4×). Por último, si no hay pesos del grupo elegido, se usan los pesos generales.

**Otros factores.** Si el factor de la red es mayor que el objetivo, el resultado de la red se reduce con el promedio de área en el espacio de trabajo (luz lineal). 3× es el resultado de la red de 4× reducido a 3/4, y 1.5× el de la red de 2×. Si el objetivo supera 4×, el resultado de 4× se termina de ampliar con Catmull-Rom (6× · 8× · 12×). No hay una red específica para 3×. Las mediciones del 3× obtenido reduciendo el resultado de la red de 4× están en [9.12](#912-restauración-aprendida-decisiones-de-diseño).

**Alfa.** Las demás etapas trabajan con color premultiplicado, pero a la red se le pasan por separado el color sin premultiplicar y el alfa. El color sin premultiplicar es el color premultiplicado dividido entre el alfa. Las zonas transparentes (alfa inferior a 24/255) se rellenan extendiendo el color del entorno hasta $`R + 3 = 10`$ píxeles, para que el color sin sentido del lado transparente (normalmente negro) no entre en el campo receptivo y cree un borde. Las zonas tenues sin un color más denso a esa distancia (halos y sombras suaves) no tienen de dónde tomarlo, así que conservan su propio color, que después se extiende $`R = 7`$ píxeles hacia el lado transparente. El plano alfa se pasa a la red como una imagen gris y se usa la media de los tres canales del resultado. El color que da la red se multiplica por el alfa que da la red y se entrega a las etapas posteriores. La red es no lineal, así que, si se le pasa el color premultiplicado tal cual, los bordes del color y los del alfa se levantan de forma distinta y el color de los bordes semitransparentes se tuerce. En el borde semitransparente de una figura de un solo color, la entrada premultiplicada se desviaba 44 niveles y la entrada sin premultiplicar 0 niveles.

**Etapas después de la red.** El preajuste 「Restauración aprendida · red neuronal pequeña」 desactiva la consistencia, el límite de celda, el enfoque y el suavizado, porque aplicados después de la red empeoraban el resultado ([9.12](#912-restauración-aprendida-decisiones-de-diseño)). No se usa junto con la ampliación por etapas, porque la red ve de una vez la entrada a la resolución original.

### 4.23 Promedio de orientaciones

El promedio de orientaciones consiste en pasar la entrada por la red varias veces, volteada o transpuesta, devolver cada resultado a su posición y promediarlos (Timofte et al. 2016). $`f`$ es la red de [4.22](#422-restauración-aprendida-pequeña-red-convolucional) y $`g_k`$ las ocho combinaciones de volteo y transposición. El bit 1 de $`k`$ es el volteo horizontal, el 2 el volteo vertical y el 4 la transposición.

```math
\bar y = \frac1N \sum_{k=0}^{N-1} g_k^{-1}\Big(f\big(g_k\,x\big)\Big),\qquad N \in \{1, 4, 8\}
```

$`N = 4`$ son los cuatro volteos y $`N = 8`$ los ocho casos que incluyen además la transposición. Por defecto son 8 orientaciones. Lo que se suma es la salida de la red antes de recortarla a [0, 1], con una suma float32 por cada $`k = 0, 1, \ldots, N - 1`$, en ese orden. Como el divisor es una potencia de 2, el promedio es exacto. Al ser fijo el orden, los resultados de la versión WebAssembly y de la versión JS, y los de los workers y el hilo principal, son iguales. En cada orientación el píxel del resultado sigue dependiendo solo de los 15×15 píxeles del original de su entorno, así que las costuras entre teselas también son 0.

La red no está construida para ser simétrica frente a volteos y transposiciones. Por eso, con la misma imagen, se equivoca de forma algo distinta en cada orientación. Si $`e_k`$ es lo que el resultado de la orientación $`k`$ se desvía de la respuesta correcta y $`\bar e`$ su media, el error cuadrático del resultado promediado es el siguiente.

```math
\|\bar e\|^2 = \frac1N \sum_{k} \|e_k\|^2 - \frac1N \sum_{k} \|e_k - \bar e\|^2
```

El primer término es la media de los errores cuadráticos de cada orientación, y el segundo cuánto se separan entre sí los errores de las distintas orientaciones. La parte en que cada orientación se equivoca de forma distinta se cancela, y solo queda el error común a todas.

Con el modelo de 4× para JPEG que va incluido (g4q), en los 62 fragmentos de validación con entrada JPEG a 4× y frente a 1 orientación, 4 orientaciones dan de media +0.206 dB (62/62) y 8 orientaciones +0.252 dB (62/62) (`research/results/bench2/score_f_g4q_t1.jsonl` · `score_f_g4q_t4.jsonl` · `score_f_g4q_c48l5.jsonl`). Con 8 orientaciones, el SSIM cambia +0.006 y el error de dirección de los bordes −1.06° (20.43° → 19.36°). El tiempo de cálculo crece con el número de orientaciones. El número de orientaciones es un ajuste que decide el usuario; los preajustes y 「Automático」 no lo cambian.

### 4.24 Ajuste al gris

La red aprendió con imágenes en color, así que incluso con una entrada gris (píxeles cuyos tres canales tienen el mismo valor) da valores algo distintos en cada canal. El ajuste al gris devuelve a gris el resultado de las celdas cuyo campo receptivo es todo gris.

La condición es que el campo receptivo de la celda, es decir, los $`(2R + 1)^2 = 15 \times 15`$ píxeles del original de su entorno, sean todos grises. En esas celdas, en cada píxel del resultado los tres canales se recortan a [0, 1] y se sustituyen por su media. $`y_c`$ es el canal $`c`$ de la salida de la red, ya pasada por el promedio de orientaciones, y $`x`$ el valor de entrada de esa celda.

```math
v_c = \mathrm{clip}\big(y_c + x,\ 0,\ 1\big),\qquad
u = \tfrac13 \sum_c v_c
```

Los tres canales del resultado toman el valor $`u`$.

Si en el campo receptivo no hay base para el color, la respuesta correcta también se considera gris. Cuando la respuesta correcta es el gris $`g`$, $`u`$, que es la proyección de los valores recortados sobre el eje gris, no aumenta el error respecto a la respuesta correcta.

```math
\sum_c (v_c - g)^2 = \sum_c (v_c - u)^2 + 3\,(u - g)^2 \ \ge\ 3\,(u - g)^2
```

La decisión solo mira la entrada en coordenadas absolutas, así que es la misma se corten como se corten las teselas. Las celdas a cuyo campo receptivo llega aunque sea un solo píxel de color se dejan como están. Va después del promedio de orientaciones y antes de la eliminación de la cuadrícula de celdas ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas)). El objetivo no es el PSNR, sino eliminar el color corrido. En el resultado de una imagen gris la diferencia entre canales pasa a ser 0, de modo que el invariante 「Conservación del blanco y negro」(흑백 유지) se cumple también con la restauración aprendida ([9.1](#91-invariantes)). Las mediciones de la diferencia entre canales y del PSNR están en [9.13](#913-ajuste-al-gris-y-eliminación-de-la-cuadrícula-de-celdas).

### 4.25 Eliminación de la cuadrícula de celdas

Al ver muy ampliado el resultado de la restauración aprendida puede apreciarse un mosaico tenue del tamaño de la celda. Se mide con el indicador de cuadrícula $`G`$.

```math
g(V) = \frac{D_{\mathrm{b}}(V)}{D_{\mathrm{in}}(V)},\qquad
G = \frac{g(U)}{g(I_{\mathrm{gt}})}
```

$`D_{\mathrm{b}}`$ es la media de la diferencia (en valor absoluto) de los pares de píxeles vecinos en horizontal o vertical que cruzan una frontera entre celdas, y $`D_{\mathrm{in}}`$ la media de los pares que quedan dentro de una celda. Se divide entre la misma razón de la respuesta correcta $`I_{\mathrm{gt}}`$ porque hay imágenes, como documentos o pantallas, cuya respuesta correcta también tiene líneas alineadas con las fronteras entre celdas. Se calcula por fragmento y se mira la mediana. $`G = 1`$ significa igual que la respuesta correcta; si es mayor que 1, hay un mosaico del tamaño de la celda.

No aparece por falta de entrenamiento: es una propiedad de la estimación que minimiza el error ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado)). El indicador de cuadrícula se mide con `research/learn/grid_check.py`, y los valores comparados con ampliadores bicúbico y de mínimos cuadrados lineales están en [9.13](#913-ajuste-al-gris-y-eliminación-de-la-cuadrícula-de-celdas).

**Filtro.** Se aplica en horizontal y en vertical un filtro simétrico $`K_s`$ con ceros en las componentes de periodo $`s`$ píxeles, el factor de la red (frecuencias de $`1/s,\ 2/s,\ \ldots`$ ciclos por píxel).

```math
K_s = \mathrm{box}_s \ast \tfrac12[1,\ 1] \ast [-a,\ 1 + 2a,\ {-a}]\ \ (s = 2, 4),\qquad
K_3 = \mathrm{box}_3 \ast \tfrac14[1,\ 2,\ 1] \ast [-a,\ 1 + 2a,\ {-a}]
```

$`\mathrm{box}_s`$ es el promedio de caja de longitud $`s`$, que crea ceros en $`k/s`$. La corrección de 3 taps $`[-a,\ 1 + 2a,\ {-a}]`$ suma 1 y compensa la caída de la banda de paso hasta la frecuencia de Nyquist del original. Los taps reales son los valores de `CNN_DG` (se dan con seis decimales). Los taps de 3× son para una red de 3× y no se usan con las redes incluidas en v1.4.0 (2 y 4×).

| Factor de la red | $`a`$ | Taps |
|---|---|---|
| 2 | 0.386 | −0.096608 · 0.25 · 0.693216 · 0.25 · −0.096608 |
| 3 | 0.820 | −0.068367 · 0.014966 · 0.318367 · 0.470068 · 0.318367 · 0.014966 · −0.068367 |
| 4 | 0.967 | −0.120824 · 0.125 · 0.370824 · 0.25 · 0.370824 · 0.125 · −0.120824 |

**Coring.** El valor filtrado $`d`$ no se usa tal cual: la componente retirada $`r`$ solo se descarta cuando es pequeña. $`o`$ es el resultado de la red (valores sRGB) ya pasado por el promedio de orientaciones y el ajuste al gris.

```math
d = K_s \ast o,\qquad r = o - d,\qquad m = \max_c r_c^2,\qquad
u = d + r \left(\frac{m}{m + T^2}\right)^2,\qquad T = \frac{5}{255}
```

Una $`r`$ pequeña se toma por cuadrícula y se descarta; una $`r`$ grande se toma por un contorno o un trazo de verdad y se devuelve. Como $`m`$ es el máximo de los tres canales, los tres se multiplican por la misma razón. $`u`$ se recorta a [0, 1] y se devuelve a valores del espacio de trabajo. El umbral $`T`$ se eligió en 5 niveles con los 62 fragmentos de exploración. En los 62 fragmentos de validación con entrada JPEG a 4× (resultado con 8 orientaciones), $`G`$ baja de 1.42 a 1.15, por debajo de la bicúbica (1.18), y el PSNR cambia −0.02 dB (valores medidos con los pesos de 4× para JPEG de cuando se diseñó la eliminación de la cuadrícula de celdas). El caso sin coring, usando $`d`$ tal cual, y los valores por umbral están en [9.13](#913-ajuste-al-gris-y-eliminación-de-la-cuadrícula-de-celdas).

**Cuándo se usa.** Solo se aplica cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 (`cfg.cnn.dg`). En 「Precisión」 queda el resultado de la red tal cual. El cálculo se hace una vez, en doble precisión, en el dominio sRGB en el que trabaja la red. Se calcula un margen adicional igual a la semianchura del filtro, y como el píxel del resultado depende solo de la salida de la red en coordenadas absolutas, no depende de las teselas. El promedio de área y el Catmull-Rom que ajustan a otros factores vienen después.

### 4.26 Clasificador de 12 subclases y grupos

Sobre las mismas 27 características del clasificador de 9 clases se añade otra regresión logística multinomial de la misma forma que la de [4.15](#415-clasificador-de-9-clases) (`AUTO_FINE`). La estandarización se hace aparte, con la media y la desviación típica del entrenamiento de este clasificador. Las clases son 12 subclases.

| 12 subclases | En 9 clases | Grupo de pesos |
|---|---|---|
| Fotografía actual | Fotografía | Imágenes naturales |
| Fotografía antigua | Fotografía | Imágenes naturales |
| Pintura | Pintura | Imágenes naturales |
| Xilografía y estampa impresa | Ilustración | Imágenes naturales |
| Dibujo y grabado | Dibujo lineal | Imágenes naturales |
| Ilustración vectorial | Ilustración | Gráficos vectoriales |
| Dibujo lineal vectorial | Dibujo lineal | Gráficos vectoriales |
| Logotipo | Logotipo | Gráficos vectoriales |
| Píxel | Pixel art | Gráficos vectoriales |
| Documento | Documento | Texto y pantallas |
| UI | UI | Texto y pantallas |
| Cómic | Cómic | Cómic |

La probabilidad de un grupo de pesos $`r`$ es la suma de las probabilidades de las subclases que contiene. El grupo de mayor probabilidad es el grupo de la imagen, y esa probabilidad es la confianza.

```math
P(r) = \sum_{k \in r} P(k \mid \mathbf x),\qquad
\text{confianza} = \max_r P(r)
```

Se suman en grupos, en lugar de usar las subclases tal cual, porque este clasificador casi siempre se equivoca dentro del mismo grupo (ilustración vectorial ↔ dibujo lineal vectorial ↔ logotipo, pintura ↔ xilografía ↔ dibujo). El grupo solo se usa para elegir los pesos especializados de la restauración aprendida y la configuración de percepción ([4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)). Si la confianza es inferior a 0.7 (`AUTO_ROUTE_MIN`), se usan los pesos generales y la configuración global (all). Las imágenes que el clasificador de 9 clases ha fijado como pixel art por su estructura se asignan al grupo de gráficos vectoriales con confianza 1.

Este clasificador no se usa para la decisión de 9 clases (`AUTO_FLAGS.fine9` desactivado), porque los preajustes y los valores explorados están ajustados a la decisión del clasificador anterior, y al cambiar solo la decisión la vía del motor empeoraba. En la nota de 「Automático」 de la pantalla aparece de dos formas. 「Subclase: …」 solo se escribe cuando la primera subclase está dentro de la misma clase que la decisión de 9 clases (subclases de fotografía · ilustración · dibujo lineal). 「Grupo: … %」 es el grupo y la confianza, y no se escribe en las imágenes fijadas como pixel art. Las cifras de validación cruzada y las mediciones al cambiar la decisión de 9 clases están en [9.14](#914-clasificador-de-subclases-y-grupos).

### 4.27 Adopción de la restauración aprendida por 「Automático」 y configuración de percepción

Tras fijar el preajuste y el ajuste medido, 「Automático」 cambia a la restauración aprendida si la combinación de esa imagen está en la tabla de adopción `AUTO_CNN`. La clave de la combinación es la clase asignada por el clasificador de 9 clases + el factor de ancho y alto (2, 3, 4, 6 u 8) + la entrada (c imagen limpia · q archivo JPEG). En la tabla solo figuran las combinaciones que, en los fragmentos de validación del benchmark con imágenes reales, superaron la regla de adopción frente al 「Automático」 anterior.

```math
\text{adopción} \iff \bar\Delta_{\mathrm{PSNR}} > 0 \ \wedge\ n_{+} \ge \tfrac23\,n \ \wedge\ \bar\Delta_{\mathrm{SSIM}} \ge -0.003 \ \wedge\ \bar E_{\mathrm{dir}} \le 1.1\,\bar E_{\mathrm{dir}}^{\text{anterior}}
```

$`\bar\Delta_{\mathrm{PSNR}}`$ es la media de las diferencias de PSNR por fragmento, $`n_{+}`$ el número de fragmentos que mejoran y $`n`$ el número de fragmentos de esa combinación. $`\bar\Delta_{\mathrm{SSIM}}`$ es la diferencia del SSIM medio y $`\bar E_{\mathrm{dir}}`$ el error medio de dirección de los bordes ([4.20](#420-métricas)). Los fragmentos de una combinación son los fragmentos de validación que el clasificador de la aplicación ve como de esa clase. Si son menos de 3, se decide con los fragmentos de validación cuya procedencia es esa clase (`research/learn/make_auto_table.py`).

La tabla incluida tiene 69 combinaciones. En las ocho clases (fotografía · ilustración · pintura · cómic · dibujo lineal · documento · UI · logotipo), a 2, 3 y 4× superaron la regla las 48 combinaciones de entrada limpia y entrada JPEG. A 6 y 8× son las 20 combinaciones de fotografía · ilustración · pintura · dibujo lineal · logotipo y 1 combinación de documento a 6× con entrada JPEG. Las combinaciones de 6 y 8× de cómic · UI y las demás de 6 y 8× de documento no se incluyeron por no tener fragmentos de validación. 12× no se validó y no se usa (`research/results/bench2/final_report.md`, [9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)).

**Una vez más sobre la imagen.** Aunque la combinación esté en la tabla, con una imagen limpia se vuelve a medir sobre esa imagen. Se reduce el centro de la imagen por el factor con el promedio de área, se vuelve a ampliar con los dos ajustes, se compara con el original y solo se cambia si $`\mathrm{PSNR}_{\text{restauración aprendida}} > \mathrm{PSNR}_{\text{ajustes actuales}}`$. Los ajustes actuales son los que quedan una vez decidido todo lo del motor (los valores explorados de restauración a gran escala, o el suavizado direccional y la ampliación por etapas medidos en esa imagen). Si la imagen es demasiado pequeña para medir, se sigue la tabla. Con un archivo JPEG, esta medición no permite medir los pesos para JPEG, porque la imagen reducida no tiene artefactos JPEG. Por eso con archivos JPEG se sigue la tabla y, si se cambia a la restauración aprendida, se omiten las mediciones del suavizado direccional y de la ampliación por etapas.

**Cuándo no se usa.** Los pesos para imágenes limpias solo se usan con formatos sin pérdida (PNG · BMP · GIF). Los WebP · AVIF · HEIC con compresión con pérdida tienen artefactos de compresión, y no hay pesos que los hayan aprendido. Los pesos para imágenes limpias toman esos artefactos por detalle y los realzan. Por eso, con estos archivos, 「Automático」 usa la vía de antes. No se impide elegir directamente la restauración aprendida en el núcleo. Tampoco se cambia cuando, con el factor automático, el renderizado no queda garantizado con los ajustes de la restauración aprendida ([4.16](#416-presupuesto-de-renderizado)).

**Pesos especializados.** La clave de la tabla `AUTO_CNN_SPEC` es grupo de pesos + factor + entrada. Solo se anota cuando, en los fragmentos de validación asignados a ese grupo (confianza de 0.7 o más), los pesos especializados superan a los generales con la misma regla de adopción ([4.26](#426-clasificador-de-12-subclases-y-grupos)). En v1.4.0 no se incluyeron pesos especializados y esta tabla está vacía. Por eso 「Automático」 elige siempre los pesos generales.

**Configuración de percepción.** Solo cuando el objetivo es 「Percepción」 y se ha fijado la restauración aprendida, 「Automático」 ajusta la intensidad de percepción $`a`$ al valor de `AUTO_POP` ([4.21](#421-nitidez-percibida)). Los valores, por grupo de pesos, son imágenes naturales 0 · gráficos vectoriales 0 · texto y pantallas 0 · cómic 0.5, y si la confianza es inferior a 0.7, el 0 global (all). Una intensidad de 0 significa que no se añaden ni el procesamiento de percepción ni la eliminación de la cuadrícula de celdas, y que se usa el resultado de la restauración aprendida tal cual. En las imágenes en las que al final no se usa la restauración aprendida, la intensidad fijada por el usuario se deja como está. Los valores son la intensidad del candidato con mayor porcentaje de votos corregido en cada grupo, sumando los votos de los 42 evaluadores de las rondas 2 y 3 de la evaluación perceptiva con entrada limpia a 4× (`research/results/pop_panel4/pooled23.json`, [9.15](#915-evaluación-perceptiva)).

### 4.28 Detección y restauración de originales blandos

**Reducción.** El píxel $`o`$ de un eje de longitud $`n`$ reducido a $`1/r`$ es el promedio de área del intervalo $`[or, (o+1)r)`$ del original. Si el extremo del intervalo cae en medio de un píxel, se da un peso igual a la longitud solapada.

```math
d[o] = \frac{1}{r} \sum_{i} w_{o,i}\, s\big[\min(i, n-1)\big], \qquad w_{o,i} = \max\big(0,\ \min(i+1,\ (o+1)r) - \max(i,\ or)\big)
```

$`w_{o,i}`$ es la longitud en que el píxel $`i`$ del original se solapa con ese intervalo. La longitud reducida $`m`$ es $`2\lceil n/3 \rceil`$ para $`r = 1.5`$ y $`\lceil n/r \rceil`$ para los demás. Como $`m \cdot r \ge n`$ y es un entero, al restaurar se obtiene exactamente $`r`$ veces y no hay interpolación de reajuste. Se aplica por separado en horizontal y en vertical (`softWeights1D`, `softShrinkPlane`). El cálculo se hace en el espacio de trabajo (luz lineal si 「Calcular en luz lineal」 está activado).

**Vías.** Si $`L`$ es el factor de ancho y alto,

```math
\text{de una vez} \iff \text{núcleo} = \text{restauración aprendida} \ \wedge\ L > 1 \ \wedge\ L \cdot r \le 4
```

En la vía de una vez, sobre la imagen reducida se aplica la restauración aprendida con factor $`L \cdot r`$ (tal como el tratamiento de otros factores de [4.22](#422-restauración-aprendida-pequeña-red-convolucional): si $`L r \le 2`$, la red de 2×; si no, la red de 4×, y la diferencia que queda se resuelve con el promedio de área). En las demás vías se aplica a la imagen reducida solo la restauración aprendida con factor $`r`$ para restaurarla al tamaño original, y luego se hace el cálculo de siempre tomando ese resultado como original.

**Lo que mide la detección.** 「Automático」 elige fragmentos de 240×240 de la imagen y mide tres cosas. Todos los errores se miden en la luminancia $`Y = 0.299R + 0.587G + 0.114B`$ (valores sRGB). El motivo es que JPEG 4:2:0 guarda el color a media resolución, y medido con los tres canales una imagen JPEG nítida se leía como blanda.

1. **Razón de octavas.** Es la diferencia de luminancia entre un fragmento $`P`$ y el mismo reducido a $`1/r`$ ($`D_r`$) y vuelto a ampliar $`r`$ veces con Catmull-Rom ($`U_r`$). Se mide con $`r`$ = 1.5 · 2 · 3 · 4 · 6 · 8 y se calcula la razón con la octava vecina.

```math
E_r = \frac{255^2}{N} \sum_{p} \Big( Y\big[U_r D_r P\big](p) - Y[P](p) \Big)^2, \qquad \kappa_r = \frac{E_r}{E_{2r} - E_r} \quad (r = 1.5,\ 2,\ 3,\ 4)
```

2. **Prueba de restauración.** El fragmento $`D_r P`$ reducido a $`1/r`$ se reduce otra vez a la mitad y se vuelve a ampliar 2×. Una vez con Catmull-Rom y otra con la restauración aprendida (red de 2× para imágenes limpias, 1 orientación). Si $`e^{\mathrm{p}}_r`$ y $`e^{\mathrm{c}}_r`$ son lo que cada resultado se aparta de $`D_r P`$,

```math
c_r = 10 \log_{10} \frac{\sum e^{\mathrm{p}}_r}{\sum e^{\mathrm{c}}_r} \ \text{dB} \quad (r = 1,\ 1.5,\ 2,\ 3,\ 4), \qquad d_{a,b} = c_a - c_b, \qquad c_{\max} = \max(c_{1.5}, c_2, c_3, c_4)
```

$`c_r`$ indica cuánto mejor que la interpolación restaura la red en la imagen reducida a ese tamaño ($`r = 1`$ es el original tal cual). En una imagen blanda, con el original tal cual la red no tiene nada que hacer ($`c_1`$ es pequeño o negativo), y al reducirla al tamaño que contiene cumple su papel. Las texturas que la red no sabe restaurar, como las pinceladas o el grano de la película, tienen un $`c_r`$ pequeño a cualquier tamaño.

3. **Razón de octavas del fragmento reducido.** Se mide la misma razón una vez más en el fragmento reducido. Si sigue blando tras reducirlo (desenfoque suave), van bien los pesos de desenfoque y JPEG.

Las sumas ($`\sum`$) se hacen sobre los fragmentos elegidos. No se calcula la razón de cada fragmento para promediarlas, sino que se suman los errores y después se calcula la razón, de modo que los fragmentos con más detalle pesan más (`softFeatures`).

**Elección de fragmentos.** La imagen se divide uniformemente en hasta 12 casillas en horizontal y en vertical y, en cada posición, se miden primero solo $`E_2`$ y $`E_4`$ (sin red, unos ms por fragmento). Entre los fragmentos cuya energía de la segunda octava $`E_4 - E_2`$ es al menos 0.5 veces la media de los explorados, se eligen hasta nueve, empezando por los de $`\kappa_2`$ mayor. Se trata de medir el lugar más nítido de la imagen. Si en una foto con solo el fondo desenfocado se midiera únicamente la zona borrosa, se perderían los detalles de la zona enfocada.

La posición del fragmento se sitúa en un múltiplo de 48. El promedio de área que se mide dentro del fragmento empieza en el primer píxel del fragmento, y al reducir de verdad empieza en el primer píxel de la imagen. En posiciones que no son múltiplo común de los periodos medidos (2 · 3 · 4 · 6 · 8 y la mitad y el ¼ posteriores a la reducción), las dos cuadrículas se desfasan. Una imagen ampliada 2× tiene $`\kappa_2`$ de alrededor de 0.1 si las cuadrículas coinciden, pero se lee como 0.5–0.9 si se desfasan un píxel ([9.16](#916-restauración-de-originales-blandos)).

**Regla.** Se mira por orden (`softDecide`).

1. **Compuerta.** Si el $`\kappa_2 \ge 0.6`$ del fragmento más nítido, la imagen es nítida. Termina sin ejecutar la red.
2. **Árbol.** Con las características reunidas se recorre un pequeño árbol de decisión (`SOFT_RULE`). $`\ell_r = \log_{10} \kappa_r`$.

| Condición | Tratamiento |
|---|---|
| $`d_{1.5,1} \ge 5.77`$, $`\ell_3 < -0.411`$ | ½, para imágenes limpias |
| $`d_{1.5,1} \ge 5.77`$, $`\ell_3 \ge -0.411`$ | ½, para desenfoque y JPEG |
| $`d_{1.5,1} < 5.77`$, $`\ell_{1.5} < -0.938`$, $`\ell_2 < -0.896`$ | ½, para desenfoque y JPEG |
| $`d_{1.5,1} < 5.77`$, $`\ell_{1.5} < -0.938`$, $`\ell_2 \ge -0.896`$ | ⅔, para desenfoque y JPEG |
| $`d_{1.5,1} < -4.263`$, $`\ell_{1.5} \ge -0.938`$, $`d_{2,1} < 1.544`$ | ⅔, para desenfoque y JPEG |
| $`d_{1.5,1} < -4.263`$, $`\ell_{1.5} \ge -0.938`$, $`d_{2,1} \ge 1.544`$ | ½, para desenfoque y JPEG |
| $`-4.263 \le d_{1.5,1} < 5.77`$, $`\ell_{1.5} \ge -0.938`$, $`\ell_2 < -1.37`$ | ½, para desenfoque y JPEG |
| $`-4.263 \le d_{1.5,1} < 5.77`$, $`\ell_{1.5} \ge -0.938`$, $`\ell_2 \ge -1.37`$ | Desactivado |

3. **Criterio de enfoque.** Aunque el árbol diga que se reduzca, si uno solo de los fragmentos elegidos es nítido se desactiva (`softFocused`). Un fragmento nítido es aquel cuya energía de la segunda octava es al menos 0.5 veces la media, cuyo $`\kappa_2 \ge 0.3`$ y cuyo $`c_{\max} - c_1 < 1`$ dB. Como las características reunidas pueden inclinarse hacia lo blando cuando hay muchos fragmentos blandos, se vuelve a mirar cada fragmento por separado.

La regla se aprende en simulaciones con respuesta correcta ([9.16](#916-restauración-de-originales-blandos)). Como la compuerta, el árbol y el criterio de enfoque se fijan juntos con los mismos datos, la herramienta (`research/soft/soft_tree.py --write`) escribe la tabla.

**Qué activa 「Automático」.** Para medir se necesita que el factor esté fijado (no automático), que sea mayor que 1×, que el lado corto de la imagen sea de al menos 240 píxeles y que no haya transparencia. Para activar se necesita que el factor de ancho y alto sea 2 y que la regla elija ⅔ o ½. Un 4× en área equivale a 2× de ancho y alto, así que se activa. En otros factores se hace la misma detección pero no se activa y solo se escribe en la nota. La regla de 4× no superó en la validación la regla de adopción.

---

## 5. El mundo físico

| Fenómeno físico | Modelo en Upscaly |
|---|---|
| Un píxel del sensor suma toda la luz que cae sobre su área | Modelo de reducción = promedio de área en luz lineal $`D`$. El objetivo de la corrección de consistencia $`DU = I`$, la medición de la ampliación por etapas y la reducción de los datos de exploración siguen todos este modelo |
| Difusión de la óptica de lentes y escáneres | Función de dispersión de punto gaussiana (σ 0.45–0.95). Se estima a la inversa con la deconvolución RL |
| La intensidad del ruido del sensor varía con el brillo | Espectro de ruido con una ganancia por tramo de brillo $`g(I)`$ |
| JPEG redondea los coeficientes DCT a enteros | Para cada coeficiente, un intervalo de cuantización de anchura $`q_k`$. El original verdadero está en algún punto dentro de ese intervalo |
| El submuestreo de color (4:2:0) registra el color a media resolución | Filtro guiado que ajusta los límites de color a los contornos de la luminancia |
| El color de la iluminación tiñe incluso las zonas claras | Regla de consenso de tres estimadores |
| Los bordes semitransparentes mezclan la luz del primer plano y del fondo en proporción a su área | Alfa premultiplicado. Mismas operaciones para el color y el alfa |
| El ojo percibe el brillo de forma casi logarítmica | Guardado en sRGB; las decisiones de dirección y contorno se toman en un plano guía de luminancia gamma |
| El espectro de potencia de las imágenes naturales es aproximadamente $`1/f^2`$ (energía parecida en cada octava) | Estimación de las octavas que faltan en la restauración de textura: intensidad de la banda del original × $`\sqrt{\log_2 L}`$ |
| El grano de película son granos finos en posiciones aleatorias | La restauración de textura es un grano que solo ajusta la cantidad de textura. La posición y la forma de la textura no están en el original |
| El ojo es sensible a los escalones (bandas) en superficies amplias e insensible al ruido muy fino | Tramado de 8 bits: traslada el error de cuantización de baja frecuencia a ruido de alta frecuencia |
| Cada pantalla y cada cámara tiene un rango de colores reproducibles (gama) distinto | Se lee el perfil de color del original, se procesa con lienzo P3 y perfil P3, y se guarda así |
| La estimación que minimiza el error es el promedio de las respuestas correctas posibles | Restauración aprendida: la red da el promedio de los originales que producen la misma entrada. El detalle que no se puede saber se deja en el promedio, sin inventarlo |
| Las estadísticas de una imagen son las mismas aunque se voltee o se intercambien ancho y alto | Promedio de orientaciones: se pasa por la red en las 8 combinaciones de volteo y transposición, se devuelve a su posición y se promedia. Los errores distintos de cada orientación se cancelan |
| En una escena gris no hay base para el color | Ajuste al gris: si el campo receptivo (los 15×15 píxeles del original del entorno) es todo gris, el resultado también es gris |
| El promedio de la celda queda fijado por la observación, y la variación dentro de la celda es incierta | La estimación de error mínimo aplana el interior de la celda y deja una cuadrícula de celdas (igual que un ampliador de mínimos cuadrados lineales). Eliminación de la cuadrícula de celdas solo en 「Percepción」 |

---

## 6. Arquitectura

### Archivos y entorno de ejecución

Toda la herramienta es un único archivo `upscaler.html` (unas 7,200 líneas, unos 3 MB con los pesos) que contiene HTML, CSS y JavaScript. No hay bibliotecas externas y no hace falta servidor. Los cuatro juegos de pesos de la restauración aprendida y el núcleo WebAssembly de la convolución también van dentro del archivo en base64, y durante la ejecución no se conecta a ningún sitio. Solo la tipografía de la interfaz (IBM Plex Sans KR) se descarga de Google Fonts; si no se puede descargar, se usa la del sistema. Se usa `CompressionStream` para el guardado PNG en flujo, Web Workers para el cálculo en paralelo y WebAssembly SIMD para la convolución de la restauración aprendida; si falta alguno, se recurre en cada caso a una vía más lenta. La versión JS que se usa cuando no hay WebAssembly SIMD solo es más lenta; su resultado es idéntico bit a bit. Si el dispositivo está en modo oscuro, se usa el tema oscuro. La ayuda, el manual y el artículo para desarrolladores son tres archivos separados, `help.html`, `instruction.html` y `paper.html` (generados por `docs/build_docs.py` en el repositorio de desarrollo a partir de `docs/help.md`, `docs/instruction.md` y el original coreano de este README, con las fórmulas en MathML). Si están en la misma carpeta que `upscaler.html`, se abren con el pequeño botón 「?」 del extremo derecho de la barra superior.

### Componentes

| Capa | Funciones principales | Función |
|---|---|---|
| Espacio de color | `S2L`, `L2S`, `enc16Linear` | Tablas sRGB ↔ luz lineal, codificador de 16 bits |
| Motor | `ENGINE_FACTORY`, `PORT` | Cálculo puro compartido por el hilo principal y los workers |
| Interpolación | `dcciStageMulti`, `ediUpsample`, `resample2D`, `interpRegion` | DCCI, remuestreo con núcleos |
| Restauración aprendida | `cnnSetModel`, `cnnForward`, `cnnRect0`, `cnnDegrid`, `cnnRegion`, `straightPlanes`, `cnnKeyFor`, `CNN_WASM`, `CNN_MODELS` | Registro de los pesos, red convolucional (WebAssembly SIMD y JS), promedio de orientaciones y ajuste al gris, eliminación de la cuadrícula de celdas, ajuste al factor, color sin premultiplicar, elección del modelo |
| Originales blandos | `softShrink`, `softRestore`, `softItem`, `softMeasure`, `softFeatures`, `softDecide`, `autoSoft`, `SOFT_RULE` | Reducción al tamaño que contiene la imagen, restauración con la red, detección de 「Automático」 |
| Restricciones | `cellRange`, `clampRegion`, `consistencyCorrectPlanar` | Límite de celda, consistencia (Thomas) |
| Restauración | `estimateNoise`, `sdctDenoise`, `qcsLuma`, `guidedFilter`, `restoreTile`, `richardsonLucy`, `denoise`, `deblock` | Ruido, JPEG, desenfoque |
| Contornos | `edgeField`, `antialiasRegion`, `crispFields`, `steepenRegion`, `pixelTile` | Suavizado direccional, redibujado, pixel art |
| Teselas | `renderTile`, `tileJob`, `cropRectFor`, `outMarginFor` | Cálculo de una tesela, planificación de márgenes |
| Preparación del original | `prepareSource`, `dctRestorePool` | Correcciones a resolución original, etapas intermedias de la ampliación por etapas |
| Paralelismo | `initPool`, `poolRun`, `runLimited` | Grupo de workers, cola, límite de fragmentos simultáneos |
| Caché | `tcGet`, `tcPut`, `tcMax`, `srcGet` | LRU de teselas de resultado, 2 originales preparados |
| Automático | `analyzeImage`, `autoClassify`, `autoFine`, `AUTO_FINE`, `autoPick`, `AUTO_BIG`, `autoAA`, `autoStage`, `AUTO_CNN`, `autoCnn`, `AUTO_POP`, `applyAutoPop`, `pickAutoScale`, `renderBudget` | Análisis, clasificación (9 clases, subclases y grupos), ajustes, adopción de la restauración aprendida, configuración de percepción, factor |
| Procesamiento del color | `estimateWB`, `colorAuto` | Balance de blancos |
| Tramado de 8 bits | `ditherTile`, `srgbF` | Tramado IGN determinado por las coordenadas |
| Percepción | `addPop`, `popMargin` | Subida de la pendiente de los contornos y del contraste local, margen de resultado |
| Textura | `texFields`, `texNoise`, `addTexture`, `texMargin` | Intensidad de textura del original, ruido por bandas, añadir solo la parte que falta |
| Gama de color | `P3_OK`, `sniffWideGamut`, `iccIsWide`, `displayP3Icc`, `p3IccpChunk` | Detección de gama amplia, lienzo P3, perfil P3 |
| Guardado | `createPngEncoder`, `exportPng`, `exportViaCanvas`, `saveAll` | PNG por filas de teselas, guardado por lotes |
| Pantalla | `render`, `drawTiles`, `detectSubjects` | Vista comparativa, recuadro del sujeto |

### Flujo de datos y caché

Para cada imagen se guardan por separado el lienzo del original, la cuadrícula y la calidad JPEG, el modelo de ruido (una vez, la primera vez que hace falta), el recuadro del sujeto y los ajustes. El resultado lleva una instantánea de los ajustes con que se creó, de modo que aunque después se cambien los ajustes, el guardado y el recálculo dan los mismos valores que ese resultado.

Las teselas de resultado se guardan en una caché LRU. El límite de la caché es el 60 % del presupuesto de memoria, y si la creación de un lienzo falla de verdad, en ese momento se aprende el 80 % del tamaño de la caché como límite de este dispositivo. Con el factor elegido por el factor automático, el límite se reduce aún más según la condición de garantía. Si el resultado no cabe entero en la caché, primero se calcula solo la mitad de la caché empezando por el centro, y el resto se calcula cuando aparece en pantalla o al guardar. Las teselas visibles que aún no existen se rellenan con el original ampliado y su cálculo se encarga en segundo plano.

### Determinismo: pantalla = resultado guardado

La pantalla, el guardado y el recálculo usan todos el mismo `renderTile`. Los procesos que miran a los vecinos (interpolación, consistencia, máscara de enfoque, suavizado direccional, redibujado) calculan un margen adicional del radio necesario y luego lo recortan, y la cuadrícula de bloques DCT y el campo de direcciones se fijan a coordenadas globales. Por eso el resultado es el mismo con independencia del tamaño y el orden de las teselas y del número de workers. Aunque se calcule troceando en teselas de 64 px, las costuras entre teselas quedan dentro de 1 nivel como máximo, y la diferencia entre dos cálculos con los mismos ajustes es 0 ([9.1](#91-invariantes)).

Con la restauración aprendida ocurre lo mismo. Cada píxel del resultado depende solo de los 15×15 píxeles del original de su entorno, en coordenadas absolutas, así que las costuras entre teselas son 0. El orden de cálculo también está fijado en uno solo, de modo que la versión WebAssembly y la versión JS coinciden bit a bit y los valores de los workers, del hilo principal y del guardado son todos iguales ([4.22](#422-restauración-aprendida-pequeña-red-convolucional)). El orden de las sumas del promedio de orientaciones también es fijo ([4.23](#423-promedio-de-orientaciones)), y la decisión del ajuste al gris y la eliminación de la cuadrícula de celdas solo miran valores en coordenadas absolutas ([9.1](#91-invariantes)).

---

## 7. Problemas y soluciones

### Calidad de imagen

| Problema | Causa | Solución |
|---|---|---|
| Borde blanco alrededor de los contornos (ringing y halos) | Las colas negativas del núcleo crean extremos que no están en el original | Recorte a los 4 vecinos en DCCI, límite de celda, limitador de rodilla en la máscara de enfoque |
| Al reducir el resultado no coincide con el original | Aunque la interpolación pase por las muestras del original, el promedio de área no cuadra | Resolver exactamente la corrección de consistencia a resolución original (Thomas) |
| La consistencia y el límite de celda se rompen mutuamente | Al ajustar una, la otra se desvía | Dos proyecciones alternas |
| Color corrido en bordes semitransparentes (error de composición de hasta 29 niveles) | El alfa y el color pasaban por operaciones distintas | Hacer que el alfa pase por las mismas operaciones que el color (0.1–4 niveles) |
| La ampliación por etapas empeoraba el resultado (−0.4 a −0.8 dB) | La referencia del límite de celda y de la consistencia era la imagen intermedia | Tomar como referencia el original (+0.03 a 0.06 dB) |
| En dibujo lineal reaparecen los escalones del original | La consistencia toma como correctos los escalones del original | Redibujado y suavizado direccional para dibujo lineal y logotipos; la exploración decide por tipo si se usa la consistencia |
| Las líneas finas se ondulan | El redibujado sobre la isolínea del 50 % no conserva la densidad de las líneas más finas que 1 píxel | Medir la anchura de la línea por densidad integrada y dejar las líneas finas como están |
| Errores de dirección de DCCI con ruido | El ruido altera la variación por dirección | Sumar a la variación un suelo de ruido $`n_{\mathrm{off}}`$ (σ de Immerkær) |
| Se borra textura tomándola por ruido | Los bloques con textura inflan el espectro de ruido | Límite superior con el suelo de ruido PCA, selección solo por alta frecuencia |
| La restauración JPEG borra incluso los detalles del archivo | La eliminación de ruido por sí sola no conoce los coeficientes originales | Proyección sobre el intervalo de cuantización (QCS) |

### Color

| Problema | Causa | Solución |
|---|---|---|
| Los preajustes cambiaban también el color | Antes los preajustes incluían balance de blancos | Separar el procesamiento del color como función aparte, por defecto 0, solo con el botón 「Color automático」 |
| Un gato naranja o una puesta de sol se tomaban por dominante de color | Solo se usaba el estimador de la media | Consenso de tres estimadores (en 54 pares, sesgo de color fuerte 13.9° → 4.0°) |
| Los límites oscuros se empastan | Interpolación en espacio gamma | Calcular en luz lineal |
| Las fotos de móvil salen apagadas tras ampliar | El lienzo sRGB comprimía los colores Display P3 dentro de sRGB (el rojo P3 quedaba en 234,51,35 en valores P3) | Leer el perfil del original, procesar con lienzo P3 y guardar con perfil P3 (cICP, iCCP) (v1.1.0) |
| Bandas escalonadas en cielos muy ampliados | Las bandas del redondeo a 8 bits se ensanchan tanto como el factor | Tramado determinado por las coordenadas (v1.1.0) |
| Al añadir textura aparecen puntos blancos en esquinas y zonas oscuras | Las estructuras fuertes y estrechas tienen mucha intensidad de banda, y en las zonas oscuras el mismo cambio es relativamente mayor | Erosión 5×5 de la intensidad de textura, cambio por píxel limitado a ±40 % del brillo (√) |
| Al desactivar 「Calcular en luz lineal」 la textura se desbordaba 1.8 veces | Se trataban los valores gamma como luz lineal y se aplicaban una raíz y un cuadrado de más | En modo gamma, el eje de brillo es el valor gamma tal cual y la relación tampoco se eleva al cuadrado. R en 12 fotos: 2.24 antes de corregir, 1.32 después (1.22 en modo luz lineal, v1.1.1) |
| La textura cambiaba el tono de colores claros y saturados | Aunque se multipliquen los tres canales por la misma relación, solo el canal mayor se recorta en su límite | Limitar la relación de aclarado al margen del canal mayor (alfa, 1). Rojo claro a 4×: cambio máximo de la proporción de color lineal 14.0 % → 2.9 % (nivel de cuantización de 8 bits, v1.1.1) |
| La intensidad de textura se desborda con entradas limpias y se queda corta con entradas degradadas | La banda más fina es la primera que recortan el desenfoque y JPEG | Medir en la banda una octava por debajo, restar la alta frecuencia que ya tiene el resultado y añadir solo la parte que falta |

### Estabilidad y entrada/salida

| Problema | Causa | Solución |
|---|---|---|
| La aplicación se detiene nada más arrancar | `updateSizeNote`, llamada al arrancar, leía un global `let` declarado tarde: error TDZ | Declarar esos globales con `var` o ponerlos al principio |
| Una medición que termina tarde se aplica a una imagen nueva | Carrera entre mediciones asíncronas | Número de petición automática `AUTO_SEQ` y comprobación `alive()` |
| Un lienzo grande queda en blanco sin lanzar excepción | Límite de superficie oculto del navegador | Si el lienzo del original es totalmente transparente, se lee el original directamente en fragmentos de 1024² para ver si hay píxeles visibles; el ensamblado del guardado busca un píxel visible en el resultado, comprueba esa posición en el lienzo y aprende el límite. Detecta incluso imágenes en las que solo se ve un punto (v1.1.1; antes solo se miraba el píxel de abajo a la derecha, y si ese píxel era transparente de por sí, no se detectaba) |
| La gama amplia de AVIF se detectaba como sRGB | Se usaba la primera caja colr del archivo, que podía ser la de una miniatura | Con `pitm`, `ipma` e `ipco` solo se mira el colr asociado a la imagen principal (v1.1.1) |
| La gama amplia de PNG se detectaba como sRGB | Si un chunk sRGB o iCCP iba antes que cICP, se paraba ahí | Se miran todos los chunks de color antes de IDAT y se aplica cICP > iCCP > sRGB. Si los primarios de cICP son no especificados (2) o un número reservado, se pasa a iCCP (v1.1.1) |
| 「Ampliar por etapas」, cambiado justo después de abrir la imagen, volvía a su valor anterior | La medición que fija el valor inicial de la casilla terminaba tarde y lo sobrescribía | Cada vez que el usuario o 「Automático」 lo fijan se incrementa un número (`STAGE_SEQ`), y si difiere del que había al empezar la medición o han cambiado las condiciones, no se aplica (v1.1.1) |
| Color corrido en los bordes y costuras entre teselas en imágenes transparentes ampliadas por etapas | En las etapas intermedias solo el alfa pasaba por un remuestreo normal | El alfa pasa por las mismas operaciones que el color (color de borde en DCCI 4×, máximo de 19–38 → 1–4 niveles; costura del logotipo 206 → 1; v1.1.1) |
| La decodificación de archivos grandes no termina | Casos en que no llega ni `onload` ni `onerror` | Se prueban por turnos tres vías con tiempos límite proporcionales al tamaño |
| Entornos en los que los workers están bloqueados | Políticas de seguridad | Tras comprobar la respuesta durante 5 segundos, se pasa al hilo principal |
| Se agota la memoria con resultados grandes | Lienzo con el resultado completo | Caché de teselas y PNG en flujo |
| Si se cambia el factor después del modo automático, los ajustes no cuadran | El modo automático decide en función de ese factor | Se avisa con `AUTO_LAST` y se pide volver a pulsar |
| La validación con entradas limpias se procesaba como si fueran JPEG | El script de validación pasaba calidad JPEG 85 incluso a las entradas limpias | Nueva validación sin información JPEG; los valores explorados de logotipo y cómic solo se usan con entradas JPEG (v1.1.0) |

### Restauración aprendida y automático

| Problema | Causa | Solución |
|---|---|---|
| El resultado de una foto gris sale teñido de color (diferencia entre R, G y B de hasta 8 niveles con la red de 2× · hasta 18 niveles con la de 4×) | La red aprendió con imágenes en color y da valores distintos en cada canal incluso con una entrada gris | Ajuste al gris: en las celdas cuyo campo receptivo (los 15×15 píxeles del original del entorno) es todo gris, los tres canales se sustituyen por su media (diferencia entre canales 0). Las celdas a las que llega color se dejan como están ([4.24](#424-ajuste-al-gris)) |
| Al ver muy ampliado el resultado, un mosaico tenue del tamaño del píxel del original (entrada JPEG a 4×, indicador de cuadrícula G 1.42; bicúbica 1.18) | La estimación que minimiza el error reduce la variación dentro de la celda, que la observación no determina. No es falta de entrenamiento (un ampliador de mínimos cuadrados lineales da 1.85) | Eliminación de la cuadrícula de celdas solo cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 % (umbral de 5 niveles, G 1.42 → 1.15, PSNR −0.02 dB). Si se elimina todo sin umbral el PSNR baja mucho, así que solo se eliminan las componentes pequeñas. En 「Precisión」 queda el resultado de la red tal cual ([4.25](#425-eliminación-de-la-cuadrícula-de-celdas), [9.13](#913-ajuste-al-gris-y-eliminación-de-la-cuadrícula-de-celdas)) |
| En el borde semitransparente de una figura de un solo color, el color se desvía 44 niveles | Se pasaba a la red el color premultiplicado. La red es no lineal, y los bordes del color y los del alfa se levantan de forma distinta | El color sin premultiplicar y el alfa se pasan a la red por separado (0 niveles). El color de las zonas transparentes se rellena extendiendo el color del entorno R+3 píxeles ([4.22](#422-restauración-aprendida-pequeña-red-convolucional)) |
| Aplicar la consistencia y el límite de celda después de la red empeora el resultado (entrada limpia a 4×: consistencia −0.362 dB · límite de celda −1.142 dB · ambos −1.423 dB) | Las dos restricciones existen para atar el resultado de la interpolación al original. El resultado de la red, sin aplicarlas, ya casi coincide con la entrada al reducirlo de nuevo ([2.1](#21-ampliar-no-crea-información)) | El preajuste 「Restauración aprendida · red neuronal pequeña」 desactiva la consistencia, el límite de celda, el enfoque y el suavizado ([9.12](#912-restauración-aprendida-decisiones-de-diseño)) |
| Los pesos para JPEG entrenados solo con la condición del benchmark (desenfoque σ 0.6 · JPEG 85) se venían abajo en otras condiciones (4×: JPEG 95 · sin desenfoque −0.45 dB, JPEG 75 · desenfoque σ 0.9 +0.31 dB) | Estaban ajustados a una sola degradación | Se entrena mezclando desenfoque (σ 0–0.9) y calidad (55–98), y la calidad se pasa como entrada (+2.74 dB · +1.59 dB). En la condición del benchmark se ceden 0.34 dB, de +2.87 a +2.53 dB ([9.12](#912-restauración-aprendida-decisiones-de-diseño)) |
| Los pesos para imágenes limpias, usados con entrada JPEG, son peores que el 「Automático」 anterior (4×: −0.076 dB, 18/62, error de dirección de los bordes 22.48° → 24.10°) | Una red que solo ha visto imágenes limpias toma los artefactos de compresión por detalle de la imagen y los realza | Se incluyen por separado pesos para imágenes limpias y pesos para JPEG, y con archivos JPEG se usan los de JPEG |
| Al pulsar 「Automático」 sobre un fragmento, la clasificación se tambalea (con fragmentos de 96 px, pintura 15/15 · dibujo 11/16 clasificados como fotografía) | En un fragmento faltan las pistas de la imagen completa | La referencia del benchmark procesa el fragmento con los ajustes fijados al pulsar 「Automático」 sobre la imagen completa ([9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)) |
| Al cambiar la decisión de 9 clases por la de un clasificador reentrenado con el material nuevo, la vía del motor empeoró (media de −0.403 dB en los 248 casos de validación del benchmark con imágenes reales; empeoraron 90 de los 124 casos cuya clase cambió) | Los preajustes y los valores explorados están ajustados a la decisión anterior | El clasificador de 9 clases se deja como está. El clasificador reentrenado de 12 subclases y grupos solo se usa para elegir el grupo de pesos y la configuración de percepción ([9.14](#914-clasificador-de-subclases-y-grupos)) |
| Los votos de la evaluación perceptiva seguían la posición y no al candidato (en las hojas de cuatro posiciones: a 2×, A 36 % · C 39 % · B 14 % · D 11 %; a 4×, C 68 %) | Cuando no puede distinguir, el evaluador elige la posición contigua a la referencia (A) o la de debajo (C) | Los candidatos se reparten por igual entre las posiciones (equilibrio de posiciones) y el peso de cada voto se corrige con la tasa de victoria de cada posición (corrección por posición). Con la corrección, el primer puesto de la ronda 2 a 2× cambia en 13 de los 24 fragmentos ([9.15](#915-evaluación-perceptiva)) |
| Una imagen ya ampliada sigue blanda aunque se amplíe más con la restauración aprendida (imagen ampliada 2× con bicúbica: 0.06 dB de diferencia con Catmull-Rom sin correcciones) | La red aprendió con entradas nítidas a nivel de píxel. Toma la pendiente suave de una entrada blanda por la forma del original | Restauración de originales blandos: se reduce primero al tamaño que contiene la imagen y después se restaura con la red. Con la misma imagen reducida a ½ y restaurada, +1.64 dB (52 de 61 imágenes de exploración) |
| La detección de originales blandos varía con el tamaño de la imagen (una imagen de 1920×1080 ampliada 2× se juzgaba siempre «nítida») | La posición de los fragmentos de detección se repartía uniformemente y se redondeaba, de modo que la cuadrícula de reducción dentro del fragmento quedaba un píxel desfasada respecto a la de la imagen (κ₂ 0.1 → 0.5–0.9). Las imágenes de la simulación eran de un solo fragmento y no lo mostraban | La posición de los fragmentos se sitúa en un múltiplo de 48 (cuadrícula de medida = cuadrícula de reducción) |
| Si se detenía 「Automático」 a medias, se borraba igualmente el valor de 「Restauración de originales blandos」 fijado a mano, y el botón quedaba bloqueado hasta terminar la medición | El valor se borraba antes de medir y la medición detenida seguía hasta el final | El valor solo se cambia después de medir, y la medición comprueba la cancelación en cada fragmento |
| Al reutilizar el original preparado con otro factor, el radio automático del enfoque era el del factor anterior (hasta v1.3.1; la misma imagen a 2× y luego a 4× daba radio 0.84, cuando el correcto es 1.68) | La clave de la caché no incluye el factor, pero el radio se fijaba con el valor de «etapas» guardado en la caché | El radio se recalcula con el factor actual. El resultado de la primera pasada no cambia y solo cambia, hasta 1 nivel, el caso reutilizado |
| En 「Precisión」 también se veía la fila de intensidad de percepción (hasta v1.3.1) | `label.row{display:block}` anulaba el atributo `hidden` | `label.row[hidden]{display:none}` |

---

## 8. Optimización

Las optimizaciones de velocidad solo se incorporaron cuando la salida es idéntica byte a byte. Se contrastan la salida de 16 bits y las estadísticas de 134 combinaciones de ajustes con la versión de referencia (`tests/engine_regression.js`). La excepción es la primera fila de la tabla de abajo, la tabla de cuadrícula interna de DCCI: es un compromiso adoptado tras medir que gana velocidad a cambio de alterar ligeramente la salida (±0.007 dB), y la versión de referencia actual es posterior a la introducción de esta tabla.

| Optimización | Contenido | Efecto |
|---|---|---|
| Tabla de cuadrícula interna de DCCI | En 6, 8 y 12×, cuadrícula de 4× en lugar de 8×. Dentro de ±0.007 dB en 25 preajustes × 1,800 pares | 25–30 % más rápido |
| Pesos direccionales de DCCI compartidos | Se calculan una vez en el plano guía y se usan para todos los canales | |
| Caché del límite de celda | Mínimos y máximos por celda una sola vez por plano de canal | |
| Canales agrupados en la consistencia | Se comparten huellas, coeficientes y pesos de interpolación sin copiar los planos de canal para entrelazarlos | |
| Total | 1024×768 → 4× 「Estándar」(표준) | 13.9 s → 12.0 s, 134 combinaciones idénticas byte a byte |
| WebAssembly SIMD para la convolución de la restauración aprendida | Agrupa cuatro canales de salida en un vector. El orden de las sumas de cada canal no cambia, así que coincide bit a bit con la versión JS (float32) | Un núcleo de CPU: 0.2–0.5 → 3–16 GMAC/s |

Además, las gaussianas se aproximan con tres desenfoques de caja (método de Kutskir), los pesos de brillo del filtro bilateral se toman de una tabla y las bandas de 16 bits se recalculan en 128 filas para ahorrar memoria. También se probó la cuadrícula de 4× por debajo de 2×, pero aunque la media subió +0.013 dB, hubo más casos que empeoraron (24 %) que casos que mejoraron (21 %) y el tiempo se duplicaba, así que no se adoptó.

El principio de incorporar una optimización solo cuando la salida es idéntica byte a byte se mantiene con la restauración aprendida. GMAC/s son mil millones de multiplicaciones-sumas por segundo. El núcleo WebAssembly (`research/wasm/conv.c`) calcula en el mismo orden que la versión JS ([4.22](#422-restauración-aprendida-pequeña-red-convolucional)) y no usa la multiplicación-suma fusionada, porque al fusionar hay un redondeo menos y el valor cambia. Que las dos versiones coinciden se comprueba en una capa de convolución (`research/wasm/bench_conv.js`, 0 valores con bits distintos) y, en la vía de procesamiento de la aplicación, con los bytes de la salida de 16 bits (`tests/cnn_engine.js` ②).

Los cuellos de botella que quedan son la interpolación DCCI (por canal), la corrección de consistencia y el remuestreo. Es difícil reducirlos mucho sin cambiar la salida. La restauración aprendida tiene de por sí un volumen de cálculo grande. La red de 4× hace unas 126 000 multiplicaciones-sumas por cada píxel del original, y con promedio de orientaciones se multiplica por el número de orientaciones: 8 veces con 8 orientaciones. Para ir más rápido, se baja el promedio de orientaciones a 「1 orientación (rápido)」(1방향 (빠름)).

---

## 9. Verificación

### 9.1 Invariantes

`tests/verify_suite.js` carga el script de la aplicación tal cual en un DOM simulado y recorre de principio a fin la vía de procesamiento real.

| Elemento | Esperado | v1.1.1 |
|---|---|---|
| Costuras entre teselas (29 preajustes, teselas de 64 px) | Máximo 1 como mucho | Todas con máximo 1 como mucho |
| Costuras entre teselas en ampliación por etapas (lanczos3 4×, edi 2×, pixelart 4×) | 0 | 0 · 0 · 0 |
| Determinismo (5 preajustes calculados dos veces) | 0 | 0 |
| Identidad a 1× sin procesar | 0 | 0 |
| Exactitud bit a bit del vecino más próximo a 3× | 0 valores discrepantes | 0 |
| Conservación del blanco y negro (diferencia máxima entre R, G y B en 29 preajustes) | 0 | 0 |
| Color de bordes con alfa (alfa del 5 % o más) | Máximo 4 | 4 |
| Color de bordes con alfa y costuras entre teselas en ampliación por etapas a 4× (foto y logotipo × lanczos3 y edi) | Máximo 4 · 1 como mucho | 4 · 0, 0, 1, 1 (en v1.1.0, color 22–38 y costura del logotipo 206) |
| Ida y vuelta de la tabla de luz lineal (256 niveles) | 0 discrepancias | 0 |

Los invariantes se midieron con el tramado de 8 bits activado (por defecto). Salvo el elemento de alfa en la ampliación por etapas, son iguales que en v1.0.0. Los 29 de la tabla son el número de preajustes de ampliación (sin contar los cuatro preajustes de solo corrección, a 1×), y es el valor hasta v1.3.1. En v1.4.0 se añade el preajuste 「Restauración aprendida · red neuronal pequeña」, con lo que los preajustes de ampliación son 30, y la prueba recorre los 30 (el texto que imprime la prueba sigue diciendo 29). Desde que se introdujo el ajuste al gris, la conservación del blanco y negro es 0 también con este preajuste ([4.24](#424-ajuste-al-gris)). Los invariantes de la restauración aprendida (coincidencia con la implementación de referencia, costuras entre teselas, determinismo, alfa, ajuste al gris) los comprueba aparte `cnn_engine.js`. Estas son las demás pruebas.

| Prueba | Contenido | v1.4.3 |
|---|---|---|
| `e2e_presets.js` | Procesamiento con 8 preajustes + guardado en 8 y 16 bits | ✓ 8, 45,711 · 239,731 bytes (en 8 bits, +5 % respecto a los 43,446 de v1.0.0 por el tramado) |
| `engine_regression.js` | Salida de 16 bits y estadísticas de 134 combinaciones contrastadas con la versión de referencia | 134/134 idénticas byte a byte |
| `worker_test.js` | Tesela del worker = cálculo en el hilo principal | Idénticas byte a byte |
| `alpha_probe.js` | Error de color en bordes semitransparentes por preajuste | |
| `e2e_autoscale.js` | Factor automático: con presupuesto de 600 MB, 512² y 800×600 → 8×, 4000×3000 → 2×. Con vecino más próximo y DCCI en tres etapas (textura activada), la garantía se mantiene tras pulsar 「Automático」, y los factores mayores no quedan garantizados con los ajustes de 「Automático」 de ese factor (6 casos). 4000×3000 con la clasificación fijada en la UI, 「Automático」 desde 1.25× → 2× | 4000×3000 daba 4× en v1.1.0. A 4×, el resultado tiene 192 MP y solo el PNG comprimido acumula hasta unos 300 MB, así que no queda garantizado. En el caso de la UI, las versiones anteriores a v1.1.1 se quedaban en 1.25× con 「Sin garantía」(보장 없음) |
| `e2e_auto_stale.js` | Aviso de cambio de factor después de Automático; ejecución bloqueada mientras Automático avanza (se libera al 100 %); aviso al elegir un preajuste tras Automático, y la medición en curso se detiene | ✓ 2 (v1.2.1: ambos ✗) |
| `e2e_stage_force.js` | Ampliación por etapas forzada e indicador, conservación del cambio del usuario durante la primera medición | ✓ 2 (en v1.1.0 se sobrescribían ambos) |
| `blank_canvas.js` | Detección de lienzo en blanco: 6 casos de lectura del original, 4 de guardado desde lienzo | ✓ 10 (v1.1.0 fallaba 4 casos: esquina inferior derecha transparente y solo un punto visible) |
| `gamut_sniff.js` | Detección de gama amplia: 5 casos de colr de la imagen principal en AVIF, 4 de orden de los chunks de color en PNG, 5 de metadatos o cajas de más de 2 MB antes de la información de color (XMP extendido en JPEG, chunks de texto en PNG, mdat de AVIF antes de meta), 4 de número de primarios en cICP (no especificado, reservado, sRGB) | ✓ 18 (v1.1.0 fallaba 10) |
| `dither_probe.js` | Indicador de bandas del tramado de 8 bits | [9.7](#97-tramado-de-8-bits) |
| `texture_seam.js` | Con textura activada: costuras, determinismo, blanco y negro, tono de colores claros | Costura máxima 1 (igual que con textura desactivada), 0 entre dos cálculos, 0 en blanco y negro, cambio de proporción de color en rojo claro 2.9 % (14.0 % en v1.1.0) |
| `pop_seam.js` | 「Percepción」: uniones de teselas · determinismo · escala de grises · sin halo (dentro del rango del entorno del resultado Precisión) · modo gamma · tono de colores brillantes · bordes donde solo cambia la opacidad | Unión como máximo 1 (igual que Precisión), 0 entre dos cálculos, escala de grises 0, como máximo 0.9 niveles por encima del rango del entorno (redondeo de 8 bits), cambio de razón de color del rojo brillante 2.8 %, diferencia de color en bordes de opacidad como máximo 1 (24 antes de la corrección, 18 en un degradado blanco) |
| `p3_browser.js` | Conservación del color P3 en Chromium real (primarios y colores mezclados, incluida la simulación de entornos en los que se bloquean las imágenes blob: y `createImageBitmap` convierte a sRGB) | [9.9](#99-display-p3) |
| `build_docs.py --check` | Si `help.html`, `instruction.html` y `paper.html` coinciden con sus fuentes (`docs/*.md`, README); enlaces internos y fórmulas | al día ✓ |
| `docs_browser.js` | En Chromium real: el botón 「?」 de la aplicación y la tecla <kbd>?</kbd> → ayuda en una pestaña nueva, pestañas superiores de los tres documentos, 376 enlaces internos, 386 fórmulas en MathML, sin desbordamiento a 390 px, resorte del marcador de pestaña | ✓ 13 |
| `view_pixels.js` | Si el original ampliado en pantalla (solo el original, lado izquierdo de la comparación, relleno antes de los mosaicos) es la B-spline cúbica de la aplicación (tablero blanco y negro, comparado con valores calculados aparte), sin escalones de píxel; lienzo 1:1 con relación de píxeles 3 | ✓ 8, diferencia máxima ≤ 1 (v1.3.0: más de 110 con la interpolación del navegador) |
| `cnn_engine.js` | Núcleo de restauración aprendida: ① como máximo 1 nivel en 8 bits respecto a la implementación de referencia de investigación (el mismo cálculo que el entrenador) ② versión WebAssembly = versión JS (bytes de la salida de 16 bits idénticos) ③ costuras 0 se corten como se corten las teselas ④ determinismo (0 entre dos cálculos) ⑤ bordes con alfa (lo opaco queda opaco, lo transparente queda transparente, el color no se corre, las zonas de alfa muy bajo conservan su color) ⑥ con factores distintos del de la red (1.5× · 6× · 8×), el promedio en luz lineal coincide con el resultado al factor de la red ⑦ promedio de 4 y 8 orientaciones = implementación de referencia volteada, transpuesta y promediada (dentro de 1 nivel), costuras 0 ⑧ eliminación de la cuadrícula de celdas (dentro de 1 nivel respecto a valores calculados aparte, el indicador de cuadrícula baja, solo en 「Percepción」) ⑨ ajuste al gris (imagen gris → resultado gris: 1 y 8 orientaciones, 2, 3 y 6×, 「Percepción」, alfa. En imágenes con gris y color mezclados, solo la parte gris; costuras 0) | ✓ 50 |
| `cnn_browser.js` | Restauración aprendida en Chromium real: elección del núcleo y del promedio de orientaciones y sus notas, ejecución a 4× con el preajuste 「Restauración aprendida · red neuronal pequeña」, tesela del worker = cálculo en el hilo principal, versión WebAssembly del hilo principal = versión JS, resultado del navegador = resultado de Node | Superada (las tres comparaciones, idénticas byte a byte) |
| `e2e_auto_cnn.js` | 「Automático」 y restauración aprendida: ① no elige las combinaciones que no están en la tabla de adopción ② archivo JPEG + combinación adoptada: la elige y desactiva las demás correcciones y la ampliación por etapas ③ con una imagen limpia, solo si al medir en esa imagen resulta mejor ④ a 6 y 8× la elige si está en la tabla; a 12× y con otros formatos con compresión con pérdida (WebP, AVIF, etc.) no la elige ⑤ el cálculo de teselas con los ajustes elegidos llega hasta el final ⑥ grupo de pesos (pesos especializados solo si la confianza es de 0.7 o más y los pesos especializados de esa combinación van incluidos y están adoptados) ⑦ configuración de percepción (solo en 「Percepción」, solo con restauración aprendida; con intensidad 0 %, `cfg.pop` = 0) ⑧ se conservan los ajustes que el usuario cambia mientras se mide | Superada |
| `soft_engine.js` | Motor de la restauración de originales blandos: promedio de área de la reducción (con factores fraccionarios) y tamaño, tamaño del resultado y costuras entre teselas de las dos vías (de una vez, restaurar y luego ampliar), determinismo, alfa, clave, lo eliminado y las estadísticas a 1×, resultado de reutilizar el original en caché con otro factor = resultado calculado de nuevo | ✓ 21 |
| `e2e_auto_soft.js` | Detección de originales blandos de 「Automático」: no toca las imágenes nítidas ni las enfocadas solo en una parte, reduce a ½ las imágenes empastadas, lo decidido = resultado de aplicar aparte la tabla de reglas, solo se activa a 2× y en otros factores solo avisa, se recuerda por imagen, cancelación, cambio de factor y cierre durante la medición, posición de los fragmentos en múltiplos de 48 | ✓ 15 |
| `research/wasm/bench_conv.js` | Solo el núcleo de convolución: la salida de la versión WebAssembly SIMD y la de la versión JS (float32) contrastadas bit a bit en seis formas de capa, velocidad | 0 valores con bits distintos; un núcleo de CPU: 0.2–0.5 → 3–16 GMAC/s |

### 9.2 Datos

En `data/ds` hay 567 originales divididos en 9 clases. Incluyen también variantes creadas a partir del mismo original con distinta calidad JPEG, reducción, desenfoque, ruido, simulación de escaneo, etc.

| Clase | Fotografía | Ilustración | Pintura | Cómic | Dibujo lineal | Documento | UI | Logotipo | Píxel | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| Imágenes | 135 | 152 | 36 | 45 | 40 | 55 | 38 | 43 | 23 | 567 |

`data/big` es para la exploración de la restauración a gran escala (`research/search/prep_big.py`). Para cada clase se separan 3 imágenes de exploración y 3 de validación, se toma como respuesta correcta el fragmento de 256 px con más detalle de cada original y se crean cuatro entradas.

| Condición | Entrada | Respuesta correcta |
|---|---|---|
| Degradación realista 2, 4 y 8× | Reducción de área en luz lineal → desenfoque σ0.6 → JPEG 85 (4:2:0) | Fragmento de 256 px |
| Entrada limpia 4× | Solo reducción de área en luz lineal | Fragmento de 256 px |
| Imagen grande 4× (solo validación) | Degradación realista de los 384–512 px centrales | Ese fragmento |

La restauración aprendida se entrena y se mide con un material reunido de nuevo, `data/learn` (unos 25 GB; queda fuera de git y se regenera siguiendo los pasos de `research/learn/README.md`). El material descargado es solo CC0 y de dominio público. Entran también unos pocos originales de `data/ds`, pero las imágenes de origen de los fragmentos de evaluación de `data/big` se excluyeron del entrenamiento. El material y el benchmark con imágenes reales se describen en [9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales).

### 9.3 Preajustes gráficos y automático para gráficos

Los 11 preajustes celuloide, coloreado digital, póster, cómic, dibujo lineal, documento, manuscrito, plano, UI, texto de pantalla y logotipo activan la consistencia; en celuloide el suavizado direccional baja al 50 %, y en coloreado digital y póster al 75 %. Son ajustes con los que, en 29 imágenes de ajuste y 30 de validación degradadas con desenfoque + JPEG, PSNR y SSIM suben 0.2–0.6 dB y los escalones de los bordes a 45° y similares (error de dirección) se mantienen dentro del 10 % respecto al original. Cuando el modo automático para gráficos pasó a elegir el suavizado direccional midiéndolo en cada imagen, en 59 gráficos la media fue de +0.44 dB y el error de dirección de los bordes de −8.4 %.

### 9.4 Exploración de la restauración a gran escala

**Espacio.** Núcleo 4 × consistencia 2 × límite de celda 2 × cantidad de enfoque 19 × (radio, umbral, sobreoscilación, suavizado direccional, redibujado, multiplicador de deconvolución, multiplicador de ruido, multiplicador de restauración JPEG, ampliación por etapas) 10 cada uno × multiplicador de σ de deconvolución 5 = **1,520,000,000,000 configuraciones**.

**Restricciones.** Respecto al modo automático actual, caída de SSIM de 0.003 como máximo y error de dirección de los bordes de +10 % como máximo.

**Procedimiento.** 1,500 al azar → reevaluación de las 150 mejores → descenso por coordenadas desde 4 puntos de partida (todas las etapas, hasta converger) → los valores pegados al extremo de un control deslizante se vuelven a explorar ampliando el rango. En total, unas 55 000 evaluaciones. El registro (`data/big/search.jsonl`) se va acumulando, así que la exploración continúa donde se dejó.

**Validación.** Diferencia de PSNR (dB) respecto al modo automático de antes de incorporar los valores explorados (preajuste + ajuste medido) en las 3 imágenes de validación apartadas. Solo se adopta en las clases y factores en los que la media sube y mejoran al menos 2 de las 3 imágenes. Toda la tabla se volvió a medir en v1.1.0 (`research/results/val_v3.json`). La validación anterior difería del uso real en dos aspectos. Primero, pasaba calidad JPEG 85 incluso a las entradas limpias, de modo que ese modo automático, que es la referencia de comparación, aplicaba restauración JPEG. Segundo, a las entradas JPEG solo les pasaba el número de calidad, sin la tabla de cuantización ni la cuadrícula, de modo que faltaba la restauración del intervalo de cuantización que se usa con archivos JPEG reales. Corregidos ambos, el ámbito de adopción no cambió, salvo la condición JPEG de logotipo y cómic.

| Clase | 2× | 4× | 8× | 4× entrada limpia | 4× imagen grande | Adopción |
|---|---|---|---|---|---|---|
| Fotografía | +1.73 | +0.36 | +0.19 | +0.94 | +0.89 | Desde 2× |
| Dibujo lineal | +1.22 | +1.08 | +0.32 | +0.42 | +1.67 | Desde 2× |
| UI | +0.84 | +0.36 | +0.15 | +0.37 | +0.22 | Desde 2× |
| Cómic | +2.27 | +0.62 | +0.07 | −0.15 | +0.44 | Desde 2×, solo entradas JPEG |
| Pintura | +2.37 | +1.46 | +0.25 | +1.50 | +1.51 | Desde 2× |
| Documento | −0.48 | +0.55 | +0.22 | +0.58 | +0.55 | Solo desde 4× |
| Ilustración | +0.28 | +0.26 | +0.04 | −0.12 | +0.16 | No se usa |
| Logotipo | +2.09 | +3.04 | +1.57 | +0.18 (1/3 imágenes) | +1.36 | Desde 2×, solo entradas JPEG |

En logotipo, al volver a medir las entradas limpias solo mejora 1 de las 3 imágenes y el error de dirección de los bordes, +14.8 %, supera la restricción (+10 %). Con entradas que han pasado por JPEG (degradación realista 2, 4 y 8×, imagen grande 4×) lo supera todo, así que solo se usa con archivos JPEG. En cómic, la media de las entradas limpias medidas de nuevo bajó a −0.15 dB, así que se le aplicó la misma condición. Las cifras de entrada limpia de fotografía y pintura bajaron, pero siguen superando la validación.

### 9.5 Clasificador

Se entrenó con las 567 imágenes usando las 27 características de `research/classifier` (`features2.py`). Las variantes procedentes del mismo original se agrupan y la validación cruzada se hace por grupos, de modo que distintas versiones de la misma imagen no entran a la vez en entrenamiento y prueba. La exactitud de la validación cruzada por grupos es del **92.9 %**. Los pesos están en `AUTO_MODEL` de `upscaler.html` como JSON en línea, y la decisión en JS coincide con la de Python en 567/567.

El clasificador de 9 clases sigue igual en v1.4.0. El clasificador de 12 subclases y grupos, reentrenado con las mismas 27 características sobre material nuevo, y el motivo por el que no se cambió con él la decisión de 9 clases se describen en [9.14](#914-clasificador-de-subclases-y-grupos).

### 9.6 Procesamiento del color

Con la regla de consenso de tres estimadores, en 54 pares de prueba el sesgo de color fuerte (ángulo respecto al neutro) bajó de 13.9° a 4.0°.

### 9.7 Tramado de 8 bits

Se mide el error de la salida de 8 bits tomando como referencia la salida de 16 bits del mismo procesamiento (`tests/dither_probe.js`). El indicador de bandas es el RMS del error tras desenfocarlo con una gaussiana σ2 (en píxeles del resultado). Las bandas son un error de baja frecuencia que abarca superficies amplias, así que persisten al desenfocar, mientras que la textura fina del tramado desaparece al desenfocar. Son 20 casos: un degradado de cielo sintético y 9 fragmentos de foto, pintura e ilustración de validación de la restauración a gran escala, ampliados 4 y 8 veces.

| Indicador (media de 20 casos, niveles) | Redondeo | Tramado | Cambio |
|---|---|---|---|
| Indicador de bandas σ2 | 0.059 | 0.033 | −44 % (unos −50 % a 8×) |
| Indicador de bandas σ4 | 0.040 | 0.017 | −58 % |
| RMS total | 0.245 | 0.340 | +39 % |

El RMS total aumenta en la medida en que el tramado añade ruido fino. Con el tramado activado, la salida del vecino más próximo a 3× sigue teniendo 0 valores discrepantes y la diferencia máxima entre R, G y B de una entrada en blanco y negro es 0.

### 9.8 Restauración de textura

Con los datos de restauración a gran escala (respuesta correcta de 256 px → reducción 4 y 8 veces → nueva ampliación) se mide la energía de la banda por encima de la frecuencia de Nyquist del original (diferencia de gaussianas con σ = 0.375·factor) (`research/texture/tex_probe.js`, resultados en `research/results/texture*.json`).

- **Relación de energía de alta frecuencia R** = resultado / respuesta correcta. La ampliación no puede crear esta banda, así que R es muy inferior a 1.
- **Error del mapa de textura** = RMS del logaritmo de la relación de energías de alta frecuencia por bloques de 16×16. Indica si la textura está donde debe estar.
- **PSNR y SSIM.** Una textura inventada no coincide en posición con la respuesta correcta, así que lo normal es que bajen.

**Ajuste de la constante.** En 9 casos, 3 imágenes de foto de exploración × (entrada limpia 4×, degradación realista 4× y 8×), se buscó con el método de la secante la constante que da R = 1, y la mediana de los 8 casos en los que se pudo ajustar R, $`C = 6.256`$, se fijó como 100 % (en v1.1.0 era 5.915; aumentó un poco al pasar a reducir el aclarado según el margen de los canales). Los ajustes son el preajuste y los valores explorados elegidos clasificando la entrada reducida, igual que 「Automático」. Varía mucho de una imagen a otra, entre 2.4 y 12, porque la cantidad de textura difiere entre fotos y una sola banda del original no basta para estimar con exactitud la energía que falta. Comprobado con las imágenes de respuesta correcta, la segunda banda del original × número de octavas fue, de las cuatro fórmulas de predicción probadas, la más exacta en fotos (energía ×÷1.45).

**Validación (3 imágenes de foto de validación × 4 condiciones = 12 casos).**

| Intensidad | R | Error del mapa de textura | Casos con mejora en ambos | PSNR | SSIM |
|---|---|---|---|---|---|
| Desactivada | 0.11 | 1.04 | | | |
| 25 % | 0.27 | 0.70 | 12/12 | −0.39 dB | −0.05 |
| 100 % | 1.22 | 0.57 | 12/12 | −2.24 dB | −0.18 |

**Otras clases.** Valores medidos con la misma constante (`research/results/texture.log`, `texture_25.log`). Los ajustes son los mismos que en 「Automático」: se clasifica la entrada reducida para elegir el preajuste, y los valores explorados de restauración a gran escala se leen tal cual de `AUTO_BIG` de la aplicación y solo se usan en sus condiciones de clase, factor y JPEG (la medición de v1.1.0 elegía el preajuste con la imagen de respuesta correcta y la clasificación de los datos, y con entradas JPEG usaba los valores explorados también en ilustración, así que difería de la aplicación real).

| Clase (casos) | Intensidad | R | Error del mapa de textura | Casos con mejora en ambos | PSNR |
|---|---|---|---|---|---|
| Pintura (12) | 25 % | 0.18 → 0.78 | 0.88 → 0.41 | 12/12 | −0.63 dB |
| Pintura (12) | 100 % | 0.18 → 8.51 | 0.88 → 0.94 | 7/12 | −4.50 dB |
| Ilustración (12) | 25 % | 0.07 → 0.11 | 1.12 → 1.01 | 10/12 | −0.12 dB |
| Ilustración (12) | 100 % | 0.07 → 0.41 | 1.12 → 0.99 | 6/12 | −1.02 dB |
| Gráficos planos (24) | 25 % | 0.27 → 0.28 | 0.67 → 0.65 | 14/24 | −0.04 dB |
| Gráficos planos (24) | 100 % | 0.27 → 0.63 | 0.67 → 0.56 | 12/24 | −0.94 dB |

En pintura todo mejora al 25 %, pero al 100 % R se desborda hasta 8.5 veces y el error del mapa de textura incluso empeora. Las pinturas a pincel tienen mucha energía en las bandas intermedias, y una constante ajustada para fotos se excede. En ilustración mejoran 10/12 al 25 %, pero R apenas sube (0.07 → 0.11), así que el efecto es pequeño. En gráficos planos (logotipos, UI, dibujo lineal, documentos) solo mejora algo más de la mitad. No se recomienda en ninguno de los dos casos.

**Resultado a la vista.** Las cifras están más cerca de la respuesta correcta al 100 %, pero en las imágenes comparativas (`research/results/texture_samples/`, de izquierda a derecha: respuesta correcta, textura desactivada, textura activada) el 100 % parece ruido en la mayoría de los casos. En escenas con textura densa (un motor de motocicleta, una torre de alta tensión) se ven puntos finos incluso al 25 %. En superficies lisas como rostros o piel, entre el 20 y el 30 % añade una textura sutil. Por eso el texto de ayuda recomienda 20–30 % para fotos y pintura.

### 9.9 Display P3

Se mide en Chromium real (Playwright) (`tests/p3_browser.js`). Se dibujan parches de primarios P3 en un lienzo display-p3 de Chromium, se convierten a JPEG y PNG (el codificador del navegador añade el perfil P3), se cargan en la aplicación, se amplían 2× → se guardan en PNG → se vuelve a leer el archivo guardado en un lienzo P3 y se mira el color del centro del parche.

| Parche (valores P3) | Resultado guardado en v1.0.0 | Resultado guardado en v1.1.0 |
|---|---|---|
| Rojo 255, 0, 0 | 234, 51, 35 | 255, 0, 0 (entrada JPEG 254, 0, 0) |
| Verde 0, 255, 0 | 117, 251, 76 | 0, 255, 0 (entrada JPEG 0, 255, 1) |
| Gris 128, 128, 128 | 127, 127, 127 | 127, 127, 127 |

El gris 127 es el valor de la propia imagen de prueba. El perfil ICC Display P3 generado por la aplicación también se comprobó con LittleCMS (Pillow ImageCms): los valores de P3 (200, 100, 50) y (60, 180, 220) convertidos a sRGB coinciden con los calculados con la matriz de primarios. Los JPEG y PNG con perfil sRGB y los archivos del conjunto de datos sin perfil se detectaron como sRGB, y las imágenes de prueba P3 y los archivos guardados por v1.1.0 como de gama amplia.

### 9.10 Nitidez percibida

Las 23 imágenes de validación (sin pixel art) × 3 condiciones (4× limpia, 4× degradada, 8× degradada) = 70 casos se amplían con los mismos ajustes que 「Automático」, comparando 「Precisión」 y 「Percepción」 (`research/pop/pop_probe.js`, `research/results/pop_val.json`). El error es el $`|\ln A| + |\ln C|`$ de [4.21](#421-nitidez-percibida), que cuenta por igual quedarse más romo que la referencia y pasarse de ella. El halo es la cantidad media en que el resultado supera el rango del entorno de la referencia (radio = factor) alrededor de sus contornos (a menos de 2× el factor); el ruido en zonas planas es el RMS de alta frecuencia del resultado donde la referencia es plana (30 % de menor pendiente).

| Percepción 100 % | Error (Precisión → Percepción) | Mejorados | Pendiente de contorno A | Contraste local C | Halo | Ruido en zonas planas | PSNR | SSIM |
|---|---|---|---|---|---|---|---|---|
| Fotos, 9 casos | 0.303 → 0.226 | 6/9 | 0.849 → 0.949 | 0.967 → 1.088 | +0.16 niveles | ×1.09 | −0.22 dB | −0.0003 |
| Pintura · ilustración · manga, 26 casos | 0.676 → 0.529 | 20/26 | 0.731 → 0.825 | 0.865 → 0.983 | +0.12 niveles | ×1.16 | −0.16 dB | +0.006 |
| Dibujo lineal · documentos · UI · logotipos, 35 casos | 0.621 → 0.559 | 20/35 | 0.865 → 0.949 | 0.982 → 1.078 | +0.52 niveles | ×0.95 | −0.06 dB | +0.012 |
| Total, 70 casos | 0.600 → 0.505 | 46/70 | 0.813 → 0.903 | 0.937 → 1.044 | +0.33 niveles | ×1.05 | −0.12 dB | +0.008 |

| Intensidad (total, 70 casos) | Error | Mejorados | Halo | Ruido en zonas planas | PSNR | SSIM |
|---|---|---|---|---|---|---|
| 50 % | 0.526 | 49/70 | +0.22 niveles | ×1.00 | −0.06 dB | +0.006 |
| 100 % | 0.505 | 46/70 | +0.33 niveles | ×1.05 | −0.12 dB | +0.008 |
| 150 % | 0.497 | 46/70 | +0.40 niveles | ×1.09 | −0.17 dB | +0.008 |

La pendiente de los contornos y el contraste local suben hacia la referencia, mientras que el halo y el ruido en zonas planas apenas aumentan. Las fotos y las imágenes mejoran en dos tercios de los casos o más, pero el dibujo lineal, los documentos, la UI y los logotipos en 20/35, poco más de la mitad: sus contornos ya son pronunciados y el contraste local se pasa con facilidad de la referencia. Las imágenes comparativas están en `research/results/pop_samples/` (de izquierda a derecha: referencia · Precisión · Percepción 50 % · 100 % · 150 %; 4× degradada, y una referencia de 500 px reducida a la mitad y ampliada 2×).

Al principio, 「Percepción」 añadía también un grano fino (restauración de textura, 25 % con intensidad 100 %). La medida de textura mejoraba (razón de energía de alta frecuencia R 0.13 → 0.30), pero el ruido en zonas planas se multiplicaba por 4.0 y el SSIM bajaba 0.044 (`pop_val_grain.json`), con puntos visibles en las superficies lisas. Por eso 「Percepción」 sube solo los contornos y el contraste local, y el grano fino se elige aparte con el control 「Restauración de textura」.

Todas las cifras de este apartado se midieron sobre la base del motor (los mismos ajustes que 「Automático」). La intensidad que se añade sobre la base de la restauración aprendida no se fijó con este indicador de error: se consideró una cuestión de elegir a la vista y se fijó con la evaluación perceptiva ([9.15](#915-evaluación-perceptiva)). El rango de la intensidad de percepción se amplió en v1.4.0 de 25–150 % a 0–150 %. 0 % significa que no se añade el procesamiento de percepción, y el resultado es igual que en 「Precisión」.

### 9.11 Restauración aprendida: benchmark con imágenes reales

**Material.** El material de la restauración aprendida, `data/learn`, se reunió de nuevo, aparte de los dos conjuntos de [9.2](#92-datos) (`research/learn/README.md`), porque las clases de `data/ds` que no son fotografía eran imágenes sintéticas generadas por procedimiento (el cómic eran variantes de una sola cara; el documento, listas de palabras). El material nuevo es solo CC0 y de dominio público. Las fotografías proceden del archivo de imágenes de la NASA y de fotografías antiguas; la pintura, el grabado, el dibujo y la xilografía, del Museo de Arte de Cleveland; las ilustraciones vectoriales, el dibujo lineal y los logotipos, de openclipart. Los documentos y las pantallas se compusieron con el navegador y se capturaron, y el cómic es semisintético: combina una capa de tinta y una capa de trama de puntos. Según el hash del nombre del original se apartó el 12 % para validación, y el entrenamiento no usa los originales del lado de validación.

**Benchmark.** `data/learn/bench2` son 124 fragmentos de 384×384 tomados de los originales del lado de validación (`research/learn/make_bench.py`). De cada original se toma un fragmento, y en cada clase se dividen en 8 de exploración y 8 de validación (7 y 7 en UI y cómic; no hay pixel art). Los de exploración se miran al elegir modelos y ajustes; los de validación solo se usan para decidir la adopción. La posición del fragmento es, entre los candidatos de una cuadrícula de 48 px, la más cercana al centro de la imagen una vez descartadas las zonas demasiado planas (cantidad de detalle inferior a la mitad de la mediana de los candidatos). Se trata de no elegir solo las zonas más difíciles ni tampoco zonas vacías.

| Condición | Entrada | Fragmentos |
|---|---|---|
| Entrada limpia 2, 3 y 4× | Reducción de área en luz lineal | 124 (62 de validación) |
| Entrada JPEG 2, 3 y 4× | Reducción de área → desenfoque σ 0.6 → JPEG 85 (4:2:0), también como archivo JPEG real | 124 (62 de validación) |
| 6 y 8× | Las dos entradas de arriba. Solo las cinco clases en las que una misma respuesta correcta sirve para varios factores (fotografía, ilustración, pintura, dibujo lineal, logotipo) | 80 (40 de validación) |
| Prueba de robustez 2 y 4× | JPEG 60 · desenfoque σ 0.6 / JPEG 75 · desenfoque σ 0.9 / JPEG 95 · sin desenfoque | 62 de validación |

Documento, UI y cómic se excluyeron de 6 y 8× porque en ellos la respuesta correcta de cada factor es una imagen capturada aparte a esa escala de pantalla.

**Referencia y métricas.** La referencia es el 「Automático」 de la aplicación v1.3.1 (el 「Automático」 anterior). El fragmento se procesa con los ajustes que resultan de pulsarlo sobre la imagen completa, no sobre el fragmento (`research/results/bench2/engine_auto.jsonl`), porque al pulsarlo sobre fragmentos de 96 px, pintura 15/15 y dibujo 11/16 se clasifican como fotografía y la referencia pasa a ser unos ajustes distintos de los del uso real. A la entrada JPEG se le pasan la tabla de cuantización y la cuadrícula, como con un archivo real. Las métricas son PSNR, SSIM y error de dirección de los bordes ([4.20](#420-métricas)). La regla de adopción sigue el mismo principio que en [9.4](#94-exploración-de-la-restauración-a-gran-escala): solo se decide con los fragmentos de validación, y tienen que subir el PSNR medio, mejorar al menos 2/3 de los fragmentos, bajar el SSIM medio 0.003 como máximo y quedar el error medio de dirección de los bordes dentro de +10 % (la fórmula está en [4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)).

**Resultados.** Son los valores obtenidos procesando todas las combinaciones con los cuatro juegos de pesos generales incluidos (g2c · g2q · g4c · g4q) (`research/learn/final_eval.sh`). A 2× y 4× se ejecuta la red de ese factor con 8 orientaciones. A 3× se ejecuta la red de 4× sin promedio de orientaciones (1 orientación) y el resultado se reduce con el promedio de área en luz lineal. Es el valor predeterminado de la herramienta de evaluación, y el lado desfavorable para la decisión. A 6 y 8× se sigue tal cual la vía de la aplicación: el resultado de la red de 4× (8 orientaciones) se amplía con Catmull-Rom. Las tablas de abajo las genera `research/learn/readme_tables.py` a partir de los archivos de puntuación, y todas comparan con el 「Automático」 anterior en los fragmentos de validación.

| Factor | Entrada | Fragmentos | Diferencia de PSNR | Fragmentos que mejoran | SSIM (antes → aprendida) | Error de dirección de los bordes (antes → aprendida) |
|---|---|---|---|---|---|---|
| 2× | entrada limpia | 62 | +5.75 dB | 62/62 | 0.8938 → 0.9408 | 10.53° → 6.88° |
| 2× | entrada JPEG | 62 | +3.13 dB | 60/62 | 0.8353 → 0.8891 | 14.35° → 11.35° |
| 3× | entrada limpia | 62 | +3.18 dB | 62/62 | 0.8356 → 0.8876 | 15.82° → 13.45° |
| 3× | entrada JPEG | 62 | +2.08 dB | 57/62 | 0.7618 → 0.8258 | 19.66° → 17.32° |
| 4× | entrada limpia | 62 | +3.65 dB | 62/62 | 0.7746 → 0.8551 | 18.57° → 15.75° |
| 4× | entrada JPEG | 62 | +2.53 dB | 59/62 | 0.6969 → 0.7852 | 22.48° → 19.36° |
| 6× | entrada limpia | 40 | +1.58 dB | 39/40 | 0.6503 → 0.7045 | 28.15° → 24.69° |
| 6× | entrada JPEG | 40 | +1.17 dB | 38/40 | 0.5802 → 0.6352 | 28.77° → 27.30° |
| 8× | entrada limpia | 40 | +1.33 dB | 39/40 | 0.5896 → 0.6432 | 32.09° → 27.58° |
| 8× | entrada JPEG | 40 | +0.89 dB | 37/40 | 0.5359 → 0.5890 | 32.88° → 30.01° |

Diferencia de PSNR (dB) y número de fragmentos que mejoran, por clase. Se agrupan por la clase de procedencia del fragmento.

| Clase | 2× entrada limpia | 2× entrada JPEG | 4× entrada limpia | 4× entrada JPEG |
|---|---|---|---|---|
| Fotografía | +2.95 (8/8) | +0.41 (8/8) | +1.19 (8/8) | +0.30 (8/8) |
| Pintura | +3.41 (8/8) | +1.04 (7/8) | +1.98 (8/8) | +0.52 (7/8) |
| Ilustración | +5.99 (8/8) | +3.35 (8/8) | +3.21 (8/8) | +2.03 (8/8) |
| Dibujo lineal | +4.39 (8/8) | +2.06 (8/8) | +1.81 (8/8) | +0.80 (7/8) |
| Logotipo | +10.87 (8/8) | +4.83 (7/8) | +5.45 (8/8) | +3.93 (7/8) |
| Cómic | +5.84 (7/7) | +6.14 (7/7) | +6.65 (7/7) | +7.21 (7/7) |
| Documento | +6.49 (8/8) | +4.02 (8/8) | +5.18 (8/8) | +3.50 (8/8) |
| UI | +6.09 (7/7) | +3.64 (7/7) | +4.16 (7/7) | +2.52 (7/7) |
| Todas | +5.75 (62/62) | +3.13 (60/62) | +3.65 (62/62) | +2.53 (59/62) |

La prueba de robustez mide los pesos para JPEG (8 orientaciones) con entradas JPEG distintas de la condición del benchmark.

| Entrada | 2× | 4× |
|---|---|---|
| JPEG 60 · desenfoque σ 0.6 | +2.50 dB (60/62) | +2.10 dB (60/62) |
| JPEG 75 · desenfoque σ 0.9 | +2.21 dB (54/62) | +1.59 dB (62/62) |
| JPEG 95 · sin desenfoque | +4.23 dB (61/62) | +2.74 dB (59/62) |

En las diez combinaciones suben el PSNR medio y el SSIM y baja el error de dirección de los bordes. La ganancia es máxima a 2× y pequeña a 6 y 8×, y con el mismo factor es mayor con entrada limpia que con entrada JPEG. El 3×, que se obtiene reduciendo el resultado de la red de 4×, queda algo por debajo de 4× (entrada limpia: +3.18 dB frente a +3.65 dB; 3× se midió con 1 orientación y 4× con 8). Por clases, es grande en logotipo, cómic y documento y pequeña en fotografía y pintura. Con entrada JPEG a 4×, cómic da +7.21 dB y fotografía +0.30 dB. En la prueba de robustez la media subió en las tres condiciones, y la combinación más baja es 4× con JPEG 75 · desenfoque σ 0.9, +1.59 dB (62/62).

La tabla de adopción de 「Automático」 (`AUTO_CNN`) agrupa los fragmentos no por su clase de procedencia, sino por la clase que les asigna el clasificador de la aplicación, y aplica la regla de adopción a cada combinación ([4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)). Por eso el número de fragmentos difiere del de la tabla por clases de arriba. Por ejemplo, con entrada limpia a 4×, los fragmentos que el clasificador ve como fotografía son 24. Las 69 combinaciones con fragmentos para decidir superaron todas la regla, y las ocho combinaciones de cómic · UI y las tres de documento a 6 y 8× se dejaron vacías por no tener fragmentos (`research/results/bench2/final_report.md`).

### 9.12 Restauración aprendida: decisiones de diseño

Son las mediciones que fijaron la forma de la restauración aprendida. Las filas en que no se indica otra cosa son diferencias de PSNR medidas en los 62 fragmentos de validación del benchmark con imágenes reales ([9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)), y entre paréntesis va el número de fragmentos que mejoran.

| Decisión | Medición | Conclusión |
|---|---|---|
| Poner después del motor un filtro aprendido a la resolución del resultado (al estilo de RAISR, Romano et al. 2017) | 180 muestras de documento (126 de entrenamiento · 54 de validación), filtro 9×9 sobre el plano ya pasado por la consistencia y el límite de celda. Plano en luz lineal −3.106 dB (0/54), plano gamma −0.065 dB (40/54, 2× −0.144 · 4× +0.014) | No se adopta |
| Buscar los ajustes del motor por separado para cada imagen | 47 fragmentos, degradación realista a 4×. Media de +0.27 dB (mediana +0.10 dB) sobre los valores explorados comunes a la clase. Logotipo +1.15 dB, ilustración +0.46 dB (valor que arrastran los +2.33 dB de una sola imagen), las otras seis clases +0.03–0.20 dB | Poco que ganar dividiendo más los ajustes. Se pasa a una red a la resolución original |
| Los pesos para JPEG se entrenan mezclando desenfoque (σ 0–0.9) y calidad (55–98), con la calidad como entrada | 4×, frente al 「Automático」 anterior. El orden es condición del benchmark / JPEG 60 · σ 0.6 · JPEG 75 · σ 0.9 · JPEG 95 · sin desenfoque. Modelo entrenado solo con la condición del benchmark +2.87 / +1.82 · +0.31 · −0.45 dB, modelo entrenado con mezcla +2.53 / +2.10 · +1.59 · +2.74 dB | Se incluye el modelo entrenado con mezcla |
| Pesos para imágenes limpias y pesos para JPEG por separado | Los de imágenes limpias, usados con entrada JPEG a 4×, dan −0.076 dB (18/62) frente al 「Automático」 anterior, con error de dirección de los bordes 22.48° → 24.10° | Pesos distintos para cada entrada |
| No aplicar la consistencia ni el límite de celda después de la red | Entrada limpia a 4×, frente al resultado de la red tal cual: consistencia −0.362 dB (10/62), límite de celda −1.142 dB (9/62), ambos −1.423 dB (7/62). Sin aplicarlos, la diferencia al reducir de nuevo es de 1.3 niveles a 4× · 0.5 niveles a 2× (「Automático」 anterior: 5.0 · 4.1 niveles) | El preajuste de restauración aprendida desactiva ambos |
| El promedio de orientaciones es de 8 por defecto | Pesos de 4× para JPEG incluidos, frente a 1 orientación: 4 orientaciones +0.206 dB (62/62), 8 orientaciones +0.252 dB (62/62). Error de dirección de los bordes 20.43° → 19.53° · 19.36°. El tiempo crece con el número de orientaciones | 8 orientaciones por defecto; también se pueden elegir 1 o 4 |
| A 2× se incluyen pesos específicos | Entrada JPEG a 2×, frente al 「Automático」 anterior. Reduciendo el resultado de la red de 4× (1 orientación) +2.60 dB (56/62); los pesos específicos de 2×, con 1 orientación +2.84 dB (59/62) · con 8 orientaciones +3.13 dB (60/62) | Se incluyen g2c · g2q |
| No hay una red específica para 3× | 3× obtenido reduciendo con el promedio de área el resultado de la red de 4× (1 orientación): frente al 「Automático」 anterior, entrada limpia +3.18 dB (62/62), entrada JPEG +2.08 dB (57/62) | 3× con la red de 4× |
| El alfa se pasa a la red aparte, con el color sin premultiplicar | En el borde semitransparente de una figura de un solo color, 44 niveles al pasar el color premultiplicado y 0 niveles al pasar el color sin premultiplicar | Color sin premultiplicar y alfa por separado |

El filtro aprendido a la resolución del resultado tropezó con dos obstáculos. En el plano en luz lineal, si se usa como peso el cuadrado de la pendiente de sRGB, el peso vale unos 167 con una respuesta correcta negra y unos 0.19 con una blanca, una diferencia de 860 veces. Con errores grandes entre blanco y negro la aproximación de primer orden no vale, y el objetivo se apartaba del PSNR en sRGB. Si se entrena en el plano gamma el objetivo es correcto, pero no hay ganancia media: a 4×, una ventana de 9×9 píxeles del resultado abarca unos 2 píxeles del original, de modo que en un plano que ya ha pasado por la consistencia y el límite de celda queda poca información por extraer (`research/learn/README.md`, `research/results/lf/`). El techo de los ajustes óptimos por imagen también es bajo, salvo en logotipo (`research/gap/README.md`), y por eso se pasó a una red que aprende a la resolución original.

Los pesos para JPEG, si se entrenan solo con la condición del benchmark, quedan 0.34 dB más altos en esa condición, pero con entradas de calidad alta y sin desenfoque son peores que el 「Automático」 anterior (−0.45 dB). Se interpreta que una red entrenada para quitar el desenfoque σ 0.6 y los artefactos de JPEG 85 realza en exceso las imágenes que no están desenfocadas. El modelo entrenado con mezcla sube en las tres condiciones. Los valores de la prueba de robustez del modelo entrenado solo con la condición del benchmark se midieron sin promedio de orientaciones (1 orientación), y sus valores en la condición del benchmark son +2.61 dB con 1 orientación y +2.87 dB con 8. Los valores del modelo entrenado con mezcla son todos con 8 orientaciones.

El límite de celda ([4.4](#44-límite-de-celda)) y la consistencia ([4.5](#45-corrección-de-consistencia-con-el-original)) son etapas que atan la restauración del motor al original, pero después de la red eran una pérdida. El resultado de la red, sin aplicarlas, tiene al reducirlo de nuevo una diferencia con la entrada menor que la del 「Automático」 anterior (`research/learn/cons_probe.py`). Las puntuaciones de los resultados con consistencia y límite de celda están en `research/results/bench2/score_app_c.jsonl` y `score_app_c_cons.jsonl` · `score_app_c_clamp.jsonl` · `score_app_c_cons_clamp.jsonl`.

### 9.13 Ajuste al gris y eliminación de la cuadrícula de celdas

**Ajuste al gris.** Con entradas grises (R = G = B), la diferencia entre canales del resultado era de hasta 8 niveles con la red de 2× y hasta 18 niveles con la de 4×, y desde que se introdujo el ajuste al gris ([4.24](#424-ajuste-al-gris)) es 0. `tests/cnn_engine.js` ⑨ comprueba, con 1 y 8 orientaciones, a 2, 3 y 6×, en 「Percepción」 y en imágenes con alfa, que el resultado de una imagen gris es gris, que en una imagen con gris y color mezclados solo cambia la parte gris y que las costuras entre teselas son 0.

No es un procesamiento pensado para subir el PSNR, pero se midió que no lo baja. En la validación del benchmark con imágenes reales, los fragmentos con celdas grises son 24–27 por combinación, y la variación de PSNR de esos fragmentos es, de media por combinación, de −0.004 a +0.003 dB. El peor fragmento da −0.125 dB. Es un logotipo cuya respuesta correcta es gris, y la diferencia nace del redondeo a 8 bits, así que fue la misma al cambiar el orden del recorte.

**Cuadrícula de celdas.** Al ver muy ampliado el resultado de la red se aprecia, tenue, un mosaico del tamaño del píxel del original (celda). El indicador de cuadrícula $`G`$ se mide según la definición de [4.25](#425-eliminación-de-la-cuadrícula-de-celdas) (`research/learn/grid_check.py`, mediana de los fragmentos). 1 es la misma cantidad que la respuesta correcta, y cuanto mayor, más resalta la cuadrícula. Los indicadores de cuadrícula de este apartado se midieron con los pesos de 4× para JPEG de cuando se diseñó la eliminación de la cuadrícula de celdas (entrenados 45 000 iteraciones con la condición del benchmark).

| Entrada JPEG a 4×, 62 fragmentos de validación | Bilineal | Bicúbica | 「Automático」 anterior | Red, 1 orientación | Red, 8 orientaciones | Mínimos cuadrados lineales 7×7 |
|---|---|---|---|---|---|---|
| Indicador de cuadrícula G | 1.09 | 1.18 | 1.15 | 1.43 | 1.42 | 1.85 |

La cuadrícula no aparece por falta de entrenamiento. Persiste aunque se entrene más (30 000 iteraciones 1.55 → 45 000 iteraciones 1.43) y aunque se promedien orientaciones (1.43 → 1.42). El ampliador lineal óptimo ajustado con los fragmentos de exploración da 1.85, todavía más (`research/learn/wiener_probe.py`). Es una propiedad de la estimación que minimiza el error ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado)). Tampoco bajó al sumar al resultado una función lineal del vecindario 3×3 de la entrada (−0.03 dB, 1.55 → 1.58). Por clases, es grande en fotografía y pintura (1.8–1.9) y pequeña en texto, pantallas y cómic (1.1–1.3).

**Umbral.** La eliminación de la cuadrícula de celdas devuelve al resultado del filtro que elimina las componentes periódicas la componente retirada, solo cuando esta es grande (coring, [4.25](#425-eliminación-de-la-cuadrícula-de-celdas)). Cuanto mayor es el umbral $`T`$, más se elimina. Lo que sigue son los valores de la versión con corrección de banda de paso de 5 taps, medidos en los 62 fragmentos de validación (`research/learn/degrid_probe.py`). La diferencia de PSNR es respecto al resultado de la red antes de eliminar.

| Umbral T (niveles de 8 bits) | Resultado con 1 orientación: diferencia de PSNR · G | Resultado con 8 orientaciones: diferencia de PSNR · G |
|---|---|---|
| Desactivado | 0 · 1.43 | 0 · 1.42 |
| 2 | +0.013 dB · 1.23 | +0.004 dB · 1.24 |
| 4 | +0.015 dB · 1.16 | −0.010 dB · 1.17 |
| 6 | +0.008 dB · 1.13 | −0.032 dB · 1.15 |
| 10 | −0.024 dB · 1.10 | −0.092 dB · 1.11 |
| Aplicación total (sin coring) | −0.842 dB · 1.04 | −0.990 dB · 1.04 |

Si se elimina todo sin coring, la cuadrícula baja hasta 1.04, pero el PSNR cae 0.8–1.0 dB. Con $`T`$ de 4 a 6 la cuadrícula queda al nivel de la bicúbica (1.13–1.17) y la diferencia de PSNR es de −0.032 a +0.015 dB. En fotografía y pintura el PSNR sube con cualquier $`T`$ (de +0.01 a +0.04 dB), y en texto, pantallas y cómic baja cuando $`T`$ es grande.

Lo que se incorporó a la aplicación es la versión con corrección de 3 taps y $`T = 5`$. La corrección de 3 taps da en exploración el mismo resultado que la de 5 taps (G 1.158 frente a 1.166) y es mejor que la versión sin corrección (1.215). Una base con ceros añadidos en 1/2 del periodo eliminaba menos la cuadrícula (1.195) y no se usó. El umbral se eligió con el resultado de 8 orientaciones de los 62 fragmentos de exploración (G 1.52 → 1.16, −0.020 dB) y se confirmó en los 62 fragmentos de validación.

| Diseño de la aplicación (3 taps, T = 5), 62 fragmentos de validación | G | Diferencia de PSNR |
|---|---|---|
| Resultado con 8 orientaciones | 1.42 → 1.155 | −0.019 dB |
| Resultado con 1 orientación | 1.43 → 1.136 | +0.013 dB |

Con las 8 orientaciones predeterminadas el PSNR baja un poco. Por eso la eliminación de la cuadrícula de celdas solo se aplica cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 %. En 「Precisión」 queda el resultado de la red tal cual. `tests/cnn_engine.js` ⑧ comprueba que queda dentro de 1 nivel respecto a valores calculados aparte, que el indicador de cuadrícula baja y que no se ejecuta en 「Precisión」.

### 9.14 Clasificador de subclases y grupos

**Material y método.** Se usaron 1,958 originales y 13,138 muestras del material nuevo de [9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales). Las características son las mismas 27 del clasificador de 9 clases, y las 12 subclases se distinguen de una vez con una regresión logística multinomial (`research/classifier/train_fine.py` → `AUTO_FINE`). La correspondencia entre las 12 subclases y los cuatro grupos de pesos está en la tabla de [4.26](#426-clasificador-de-12-subclases-y-grupos). Sumando las probabilidades de las subclases por clase se obtienen las 9 clases, y sumándolas por grupo de pesos, los grupos. La validación es una validación cruzada de 6 pliegues por grupos de original, en la que las muestras procedentes del mismo original forman un solo grupo.

| Decisión | Exactitud |
|---|---|
| 12 subclases | 66.1 % |
| 9 clases (suma de las probabilidades de las subclases) | 67.6 % |
| 9 clases (el clasificador anterior de 9 clases aplicado al mismo material; no es validación cruzada) | 46.5 % |
| Cuatro grupos de pesos | 94.9 % |
| Grupo de pesos, solo las muestras con confianza de 0.7 o más (queda el 91 %) | 97.8 % |

La exactitud por grupo es del 98.3 % en imágenes naturales, 93.1 % en gráficos vectoriales, 93.9 % en texto y pantallas y 91.7 % en cómic (`research/results/classifier/train_fine_report.json`). Los errores de la decisión de subclase caen casi siempre dentro del mismo grupo. Ilustración vectorial, dibujo lineal vectorial y logotipo se confunden entre sí, y también pintura, xilografía y dibujo. Por eso los pesos se eligen por grupo y no por subclase, y si la confianza es inferior a 0.7 (`AUTO_ROUTE_MIN`) se usan los pesos generales y la configuración global (all).

El 46.5 % de aquí y el 92.9 % de [9.5](#95-clasificador) corresponden a materiales distintos. El 92.9 % es la validación cruzada de las 567 imágenes de `data/ds`, y el 46.5 % es el mismo clasificador aplicado al nuevo material real. El clasificador anterior ve como fotografía la mayoría de las pinturas, dibujos y grabados reales. Incluso mostrándole las imágenes completas del benchmark, clasificó como fotografía 14 de las 16 pinturas y 11 de los 16 dibujos y grabados.

**La decisión de 9 clases no se cambió.** Al cambiar la decisión de 9 clases por la suma del clasificador nuevo y ejecutar tal cual la vía del motor (preajustes y valores explorados), el resultado empeoró. En los 248 casos de validación del benchmark con imágenes reales (2 y 4× × entrada limpia y entrada JPEG) la media fue de −0.403 dB, y de los 124 casos cuya clase cambió empeoraron 90 (`research/results/bench2/engine_auto_fine9.jsonl`). La razón es que los preajustes y los valores explorados están ajustados a la decisión del clasificador anterior. A las imágenes hechas sobre papel (dibujo, grabado, xilografía, pintura) les van mejor los ajustes de 「Fotografía」(사진) que los de 「Dibujo lineal」(선화) o 「Ilustración」(일러스트).

Por eso el clasificador de 9 clases se deja como está, y el clasificador reentrenado solo se usa para fijar el grupo de pesos. El grupo se usa para elegir los pesos de la restauración aprendida ([4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)) y para la configuración de percepción ([9.15](#915-evaluación-perceptiva)). Como en v1.4.0 solo van incluidos cuatro juegos de pesos generales (`AUTO_CNN_SPEC` está vacía), lo que hoy cambia según el grupo es la configuración de percepción. Para cambiar la decisión de 9 clases habría que reajustar a la vez los preajustes y los valores explorados ([11. Limitaciones](#11-limitaciones)).

### 9.15 Evaluación perceptiva

Qué añadir, y cuánto, sobre la restauración aprendida en 「Percepción」 no se puede decidir con el error respecto a la respuesta correcta, porque se trata de elegir lo que se ve mejor. Por eso se decidió con una evaluación en la que varios evaluadores ven los candidatos uno al lado de otro y eligen (`research/panel`, resultados en `research/results/pop_panel` · `pop_panel4`).

**Procedimiento.** Los evaluadores son modelos de lenguaje que ven imágenes, y se asignan dos modelos de forma alterna. En cada hoja de comparación se colocan la referencia (el fragmento de respuesta correcta) y hasta cinco candidatos, a 1:1, en recuadros de 384×384 píxeles (1184×832 píxeles). Los fragmentos son 24, 3 por clase, de los de exploración del benchmark con imágenes reales, y la entrada es entrada limpia. La evaluación tiene tres rondas.

1. **Ronda 1 (9 evaluadores).** Para cada candidato se anota la intensidad de nueve defectos (halo · contornos de cuchilla · escalones · falta de nitidez · ruido y grano · bandas · motivos inventados · sangrado de color · forma alterada) como ninguno · leve · claro. Se aprueba si 7 evaluadores o más consideran que no hay ningún 「claro」(뚜렷함). Se muestran también hojas de calibración con la respuesta correcta tal cual · sobreenfoque · desenfoque · vecino más próximo, y los lotes de respuestas (evaluador × grupo de imágenes) que no reconocen esos defectos no se cuentan.
2. **Ronda 2 (31 evaluadores).** En cada fragmento se elige el mejor de los candidatos aprobados. Quedan los 5 con mayor porcentaje de votos.
3. **Ronda 3 (11 evaluadores).** Se vuelve a elegir entre los candidatos que quedan y se decide el primer puesto de cada fragmento.

**2× (10 candidatos).** Dos sobre la base del motor (el 「Automático」 anterior) y ocho sobre la base de la restauración aprendida. Estos son los resultados de la ronda 1 (aprobados 195/240). El lote de imágenes naturales (8 fragmentos) de un evaluador quedó descartado por las hojas de calibración, así que el denominador de los votos de aprobado es 208 (`g1_votes.json`).

| Candidato | Fragmentos aprobados | Votos de aprobado | Defectos marcados como claros con más frecuencia (votos) |
|---|---|---|---|
| Aprendida · Percepción 50% + textura 25% | 24/24 | 207/208 | forma alterada 1 |
| Aprendida · Percepción 50% + suavizado direccional 30% | 24/24 | 206/208 | forma alterada 2, contornos de cuchilla 1, motivos inventados 1 |
| Aprendida · Percepción 50% | 24/24 | 205/208 | forma alterada 3, halo 1, contornos de cuchilla 1 |
| Aprendida · Percepción 150% | 24/24 | 205/208 | forma alterada 3, halo 1, contornos de cuchilla 1 |
| Aprendida · Percepción 25% | 24/24 | 204/208 | forma alterada 2, halo 1, escalones 1 |
| Aprendida · Percepción 100% | 23/24 | 204/208 | forma alterada 3, contornos de cuchilla 2, motivos inventados 2 |
| Aprendida · Precisión | 22/24 | 204/208 | forma alterada 2, halo 1, contornos de cuchilla 1 |
| Aprendida · Percepción 50% + redibujado de contornos 50% | 22/24 | 190/208 | halo 13, forma alterada 6, contornos de cuchilla 2 |
| Motor · Percepción 100% | 5/24 | 54/208 | halo 112, motivos inventados 69, forma alterada 66 |
| Motor · Precisión | 3/24 | 58/208 | halo 105, motivos inventados 66, forma alterada 62 |

La ronda 1 separó con claridad. Los candidatos basados en la restauración aprendida tienen un 91–100 % de votos de aprobado (22–24/24 fragmentos), y los basados en el motor un 26–28 % (3 y 5/24 fragmentos). El motivo por el que cayeron los basados en el motor es el halo (105–112 votos de 「claro」). Estos son los porcentajes de votos por grupo en la ronda 2 (antes de la corrección por posición).

| Candidato | Imágenes naturales (8) | Gráficos vectoriales (7) | Texto y pantallas (6) | Cómic (3) | Todas (24) |
|---|---|---|---|---|---|
| Aprendida · Percepción 150% | 29% | 28% | 23% | **35%** | **28%** |
| Aprendida · Percepción 50% + suavizado direccional 30% | **29%** | 28% | 23% | 24% | 26% |
| Aprendida · Precisión | 21% | 28% | **30%** | 30% | 26% |
| Aprendida · Percepción 25% | 27% | **29%** | 24% | 26% | 26% |
| Aprendida · Percepción 50% + textura 25% | 26% | 28% | 23% | 22% | 25% |
| Aprendida · Percepción 50% | 25% | 24% | 27% | 24% | 25% |
| Aprendida · Percepción 100% | 18% | 28% | 27% | 32% | 25% |
| Aprendida · Percepción 50% + redibujado de contornos 50% | 19% | 6% | 25% | 6% | 15% |
| Motor · Precisión | 4% | 0% | 0% | 0% | 2% |
| Motor · Percepción 100% | 2% | 0% | 0% | 1% | 1% |

Las rondas 2 y 3 no lograron distinguir entre los candidatos basados en la restauración aprendida. Los porcentajes de votos se agruparon cerca del azar (25 % con cuatro candidatos), y la confianza de los evaluadores fue baja 68 % · media 32 % en la ronda 2 y baja 93 % en la ronda 3. De esta evaluación solo se llevaron dos cosas a la aplicación: que también a 2× la base es la restauración aprendida, y que no se añade el redibujado de contornos (13 votos de halo en la ronda 1, 15 % de votos en la ronda 2).

**Sesgo de posición.** Cuando no podían distinguir, los evaluadores elegían la posición de justo al lado de la referencia (A) o la de debajo (C). En las hojas de cuatro posiciones de la ronda 2 a 2× fue A 36 % · C 39 % · B 14 % · D 11 %, y 2 de los 11 evaluadores de la ronda 3 a 2× eligieron C en las 24 hojas. Si el peso de cada voto se corrige con la tasa de victoria de cada posición, el primer puesto de la ronda 2 a 2× cambia en 13 de los 24 fragmentos (en 3 de ellos, un candidato que antes de la corrección compartía el primer puesto pasa a tenerlo en solitario). Por eso desde entonces se usan dos medidas. El orden de los candidatos se rota según el número del evaluador, para que cada candidato ocupe cada posición casi el mismo número de veces (equilibrio de posiciones, `balance` en `make_grid.py`), y los porcentajes de votos se corrigen con la tasa de victoria de cada posición (corrección por posición, `tally_grid.py`). La tabla de la ronda 2 a 2× de arriba da los valores antes de corregir, y el recuento corregido está en `research/results/pop_panel/adj/`.

**4× (5 candidatos, equilibrio de posiciones).** Se repitió a 4×, donde las diferencias se ven a simple vista, dejando solo las intensidades. Los candidatos son Motor · Percepción 100 %, Aprendida · Precisión y Aprendida · Percepción 50 % · 100 % · 150 %. Estos son los resultados de la ronda 1 (aprobados 65/120, 16 fragmentos).

| Candidato | Fragmentos aprobados | Votos de aprobado | Defectos marcados como claros con más frecuencia (votos) |
|---|---|---|---|
| Aprendida · Percepción 100% | 16/24 | 166/216 | forma alterada 40, falta de nitidez 28, escalones 2 |
| Aprendida · Percepción 150% | 16/24 | 166/216 | forma alterada 41, falta de nitidez 26, motivos inventados 5 |
| Aprendida · Percepción 50% | 16/24 | 163/216 | forma alterada 37, falta de nitidez 31, escalones 4 |
| Aprendida · Precisión | 16/24 | 162/216 | forma alterada 39, falta de nitidez 30, escalones 6 |
| Motor · Percepción 100% | 1/24 | 17/216 | forma alterada 113, halo 105, motivos inventados 103 |

Los cuatro candidatos basados en la restauración aprendida aprobaron en los mismos 16 fragmentos, y Motor · Percepción 100 % solo en uno. En 2 fragmentos de fotografía · 2 de pintura · 2 de dibujo y grabado · 2 de documento no aprobó ningún candidato, porque a 4× hubo muchos votos que veían 「claras」 la falta de nitidez y la forma alterada. Como las rondas 2 y 3 vieron los mismos candidatos, se sumaron los votos de los 42 evaluadores. El valor de cada celda es el porcentaje de votos corregido, y entre paréntesis va el número de votos antes de corregir.

| Candidato | Imágenes naturales (2) | Gráficos vectoriales (7) | Texto y pantallas (4) | Cómic (3) | Todas (16) |
|---|---|---|---|---|---|
| Aprendida · Precisión | **31% (26/84)** | **42% (97/294)** | **34% (51/168)** | 23% (32/126) | **36% (206/672)** |
| Aprendida · Percepción 50% | 24% (17/84) | 32% (88/294) | 23% (42/168) | **31% (32/126)** | 28% (179/672) |
| Aprendida · Percepción 100% | 19% (15/84) | 16% (56/294) | 18% (38/168) | 21% (31/126) | 17% (140/672) |
| Aprendida · Percepción 150% | 20% (20/84) | 11% (53/294) | 25% (37/168) | 24% (31/126) | 17% (141/672) |

En conjunto, precisión y percepción al 50 % recibieron más votos que percepción al 100 % · 150 %. En número de votos, 31 % · 27 % frente a 21 % · 21 %. La diferencia entre precisión y percepción al 100 % · 150 % es de 0.10 y el error típico de 0.024. La diferencia entre percepción al 50 % y percepción al 100 % es de 0.06. De los grupos, solo en cómic queda primera la percepción al 50 %. Eso sí, en cómic los votos son 32 · 32 · 31 · 31, sin diferencia, y la percepción al 50 % se adelanta tras la corrección por posición. Motor · Percepción 100 % solo pasó a las rondas 2 y 3 en el único fragmento que aprobó en la ronda 1, recibió 6 de 42 votos y se dejó fuera de la tabla (`pooled23.json`).

**Conclusión.** Se tomó como configuración de 「Percepción」 el candidato con mayor porcentaje de votos corregido en cada grupo (`AUTO_POP`). Imágenes naturales · gráficos vectoriales · texto y pantallas: intensidad de percepción 0 % (no se añade nada); cómic: 50 %. Si la confianza del grupo es inferior a 0.7, se usa el 0 %, que es el primer puesto global (all). Esta configuración solo se aplica cuando el objetivo es 「Percepción」 y 「Automático」 ha elegido la restauración aprendida, y los mismos valores se trasladan a otros factores y entradas.

Esta conclusión tiene reservas. Dentro de cada grupo, la diferencia entre el primero y el segundo ronda un error típico. La confianza de los evaluadores fue baja 65 % · media 35 % · alta 1 %, y el sesgo de posición también fue grande a 4× (C 68 % en las hojas de cuatro posiciones). Los evaluadores no son personas, sino modelos de lenguaje, y la evaluación solo se hizo a 2 y 4× con entrada limpia y con los 24 fragmentos de exploración (a 4×, los 16 aprobados) ([11. Limitaciones](#11-limitaciones)). Los tokens de subagentes gastados en las tres rondas fueron unos 6 millones a 4× y unos 12 millones a 2×.

### 9.16 Restauración de originales blandos

**Datos simulados.** Para poder juzgar con la regla de adopción hace falta una respuesta correcta, así que los originales blandos se fabricaron a la inversa a partir de originales nítidos (`research/soft/make_soft.py`). De los 118 originales sin procesar de `data/ds` se recorta el centro de 480×480 como respuesta correcta. Los originales se reparten alternando por clase entre 61 imágenes de exploración y 57 de validación, y un mismo original está solo en un lado. Cada original da 25 originales blandos para 2× (240×240). Los de 4× (120×120) se hicieron del mismo modo, y en total son 5,900 casos.

| Grupo | Cómo se fabrica |
|---|---|
| 6 originales nítidos (imágenes que no se deben tocar) | Promedio de área en luz lineal, reducción Lanczos, JPEG del promedio de área con calidad 60 · 75 · 90 · 95 |
| 7 imágenes ya ampliadas | Se reduce la respuesta correcta a un tamaño menor y se vuelve a ampliar en valores gamma: bicúbica 1.5 · 2 · 3 · 4×, bilineal 2 · 3×, Lanczos 2× |
| 5 imágenes desenfocadas | Promedio de área con desenfoque gaussiano σ 0.5 · 0.7 · 1.0 · 1.5 · 2.5 |
| 7 JPEG blandos | Bicúbica 2× (calidad 90 · 75), bilineal 2×, bicúbica 3 · 4×, gaussiana σ 1.0 · 1.5 (calidad 90) |

**Comparación de métodos.** En 2× con las 61 imágenes de exploración, se compara con ampliar directamente el original blando con la restauración aprendida (`soft_run.js`, `soft_report.py`).

| Original blando | Procesamiento | Diferencia de PSNR | Imágenes que mejoran |
|---|---|---|---|
| Nítido (promedio de área) | Reducido a ½ y restaurado | −6.78 dB | 0/61 |
| Nítido (promedio de área) | Sin reducir, pesos para desenfoque y JPEG | −2.32 dB | 1/61 |
| Bicúbica 2× | Catmull-Rom sin red | −0.06 dB | |
| Bicúbica 2× | ½, para imágenes limpias | +1.64 dB | 52/61 |
| Bicúbica 2× | ½, para desenfoque y JPEG | +1.19 dB | |
| Bilineal 2× | ½, para imágenes limpias | +0.82 dB | |
| Bilineal 2× | ½, para desenfoque y JPEG | +1.60 dB | 50/61 |
| Lanczos 2× | ½, para imágenes limpias | +1.71 dB | 51/61 |
| Bicúbica 2× JPEG 90 | ½, para imágenes limpias | +0.96 dB | 49/61 |
| Bicúbica 1.5× | ½, para imágenes limpias | +0.04 dB | |
| Bicúbica 1.5× | Sin reducir, pesos para desenfoque y JPEG | +1.06 dB | |
| Bicúbica 3× | ⅓, para imágenes limpias | +0.72 dB | 50/61 |
| Bicúbica 4× | ¼, para imágenes limpias | +0.39 dB | 47/61 |
| Gaussiana σ 1.0 | Sin reducir, pesos para desenfoque y JPEG | +2.78 dB | 55/61 |
| Gaussiana σ 1.5 | ½, para desenfoque y JPEG | +1.09 dB | 51/61 |
| Gaussiana σ 2.5 | ½, para desenfoque y JPEG | +0.43 dB | |

Se ven tres cosas. Primera: en una imagen ya ampliada, la restauración aprendida es casi igual que la interpolación sin correcciones (−0.06 dB). Concuerda con la explicación de [2.11](#211-el-punto-de-partida-es-lo-que-contiene-la-imagen-no-el-número-de-píxeles): la red no encuentra qué hacer con una entrada blanda. Segunda: si se reduce al tamaño que contiene la imagen y se restaura, la subida es grande. Qué pesos son mejores depende de cómo se ampliara (la bicúbica va mejor con los pesos para imágenes limpias; la bilineal y el desenfoque gaussiano, con los de desenfoque y JPEG). Tercera: el mismo tratamiento daña mucho a un original nítido. Por eso hace falta una detección que distinga imagen por imagen. Los valores de ⅓ y ¼ son los de la herramienta, que fue de una vez desde la imagen reducida hasta el objetivo. La aplicación trata esos dos en dos pasos a 2×, así que se quitaron de los candidatos de 「Automático」.

**Aprendizaje de la regla.** Con las imágenes de exploración, se hace crecer un árbol de decisión de forma voraz (`soft_tree.py`) a partir de las características medidas por el código de la aplicación ([4.28](#428-detección-y-restauración-de-originales-blandos), `soft_app.js --featonly`) y de la ganancia de cada tratamiento. La recompensa es la ganancia menos 25 veces la pérdida. Se cuentan con más peso los casos que empeoran para obtener una regla prudente. La profundidad es 4, las hojas tienen al menos 32 imágenes y la compuerta es $`\kappa_2 \ge 0.6`$. En 1,525 imágenes de exploración, esta regla toca 411, mejora 401 y empeora 7 (media global +0.390 dB, la peor −0.12 dB). Si se conociera de antemano el mejor tratamiento de cada imagen, el límite superior de lo que se podría ganar sería +1.135 dB.

**La primera regla se rechazó.** Al principio se pusieron como hojas todos los tratamientos (sin reducir con los pesos de desenfoque y JPEG, ⅔ · ½ · ⅓ · ¼). En la validación, a 2× de las 584 imágenes tocadas mejoraron 512 (88 %) con una media de +0.454 dB, pero tocó 2 originales nítidos y dio −7.07 dB y −6.42 dB. A 4× de las 629 tocadas mejoraron solo 396 (63 %), la media fue +0.003 dB y tocó 8 originales nítidos. Los 10 tocados eran todos 「sin reducir con los pesos de desenfoque y JPEG」. Por eso se redujeron los tratamientos a ⅔ y ½, se dejó solo 2× y se volvió a aprender.

**Validación de la regla incluida.** Se aplican a las 1,425 imágenes de validación (57 originales × 25 variantes, 2×) la detección y la vía de procesamiento de la aplicación tal cual (`soft_app.js --split val`, 1 orientación). La referencia es la restauración aprendida con los mismos ajustes pero con la restauración de originales blandos desactivada.

| Original blando | Imágenes | Tocadas | Mejoran | Empeoran | Ganancia media (las tocadas) | La peor |
|---|---|---|---|---|---|---|
| Gaussiana σ 0.7 | 57 | 3 | 0 | 3 | −0.39 dB | −0.60 dB |
| Gaussiana σ 1.0 | 57 | 7 | 5 | 2 | +1.28 dB | −2.11 dB |
| Gaussiana σ 1.0 JPEG 90 | 57 | 2 | 0 | 2 | −1.80 dB | −2.84 dB |
| Gaussiana σ 1.5 | 57 | 44 | 44 | 0 | +1.23 dB | +0.24 dB |
| Gaussiana σ 1.5 JPEG 90 | 57 | 19 | 19 | 0 | +1.00 dB | +0.23 dB |
| Gaussiana σ 2.5 | 57 | 25 | 25 | 0 | +0.45 dB | +0.08 dB |
| Bicúbica 1.5× | 57 | 1 | 0 | 1 | −2.13 dB | −2.13 dB |
| Bicúbica 2× | 57 | 30 | 29 | 1 | +2.56 dB | −2.02 dB |
| Bicúbica 2× JPEG 90 | 57 | 29 | 28 | 1 | +1.91 dB | −1.56 dB |
| Bicúbica 2× JPEG 75 | 57 | 25 | 25 | 0 | +2.17 dB | +0.04 dB |
| Bilineal 2× | 57 | 28 | 27 | 1 | +2.44 dB | −1.62 dB |
| Bilineal 2× JPEG 90 | 57 | 20 | 17 | 2 | +1.98 dB | −1.58 dB |
| Lanczos 2× | 57 | 23 | 22 | 1 | +2.78 dB | −0.05 dB |
| Bicúbica 3× | 57 | 19 | 17 | 2 | +0.50 dB | −0.49 dB |
| Bicúbica 3× JPEG 90 | 57 | 17 | 12 | 4 | +0.24 dB | −0.68 dB |
| Bilineal 3× | 57 | 27 | 27 | 0 | +0.69 dB | +0.13 dB |
| Bicúbica 4× | 57 | 36 | 35 | 1 | +0.35 dB | −0.05 dB |
| Bicúbica 4× JPEG 90 | 57 | 10 | 8 | 2 | +0.13 dB | −0.09 dB |
| Seis originales nítidos y gaussiana σ 0.5 | 399 | 0 | 0 | 0 | | |
| Total | 1425 | 365 | 340 | 23 | +1.345 dB | −2.84 dB |

De las 365 imágenes tocadas mejoraron 340 (93 %), y la media sobre toda la validación es +0.344 dB. En las imágenes tocadas, el SSIM subió una media de +0.106 y el error de dirección de los bordes fue de −14.6 %. De los originales nítidos no se tocó ninguna de las 342 imágenes, ni tampoco las 57 de la gaussiana σ 0.5. El tiempo de la detección fue, en Node de un solo hilo, de 414 ms de mediana y 691 ms como máximo. Supera las cuatro condiciones de la regla de adopción (subida de la media, mejora de al menos 2/3, SSIM −0.003 como máximo, error de dirección +10 % como máximo).

La regla es prudente. Incluso con las imágenes ampliadas 2× solo la activa en la mitad aproximadamente (30 de las 57 con bicúbica 2×). Lo que no se activa queda igual que la referencia, así que no se pierde nada.

**Con todo el flujo de 「Automático」.** Lo medido solo con la regla puede diferir del comportamiento del producto. Por eso se volvió a medir pulsando de verdad el botón 「Automático」 (`soft_app.js --auto`). Con las 365 imágenes que la regla toca y 120 al azar de las que no toca, se compara 「Automático」 con la detección activada y desactivada. La desactivada es el flujo anterior tal cual, hasta la clasificación, el preajuste, los valores explorados de restauración a gran escala y la adopción de la restauración aprendida.

| Ámbito | Imágenes tocadas | Mejoran | Empeoran | Ganancia media | La peor | SSIM | Error de dirección de los bordes |
|---|---|---|---|---|---|---|---|
| Total | 351 | 326 (93 %) | 23 | +1.317 dB | −2.84 dB | +0.1055 | −14.2 % |
| Documento | 64 | 56 | 7 | +0.388 dB | −0.84 dB | +0.0817 | −4.2 % |
| Ilustración | 89 | 89 | 0 | +1.361 dB | +0.06 dB | +0.0385 | −18.9 % |
| Dibujo lineal | 64 | 61 | 3 | +1.497 dB | −0.68 dB | +0.1701 | −23.1 % |
| Logotipo | 11 | 7 | 4 | +0.074 dB | −2.84 dB | +0.0018 | +124.4 % |
| Cómic | 65 | 62 | 2 | +2.800 dB | −0.17 dB | +0.2430 | −25.3 % |
| Pintura | 1 | 0 | 1 | −1.618 dB | −1.62 dB | −0.0383 | +28.5 % |
| Fotografía | 23 | 21 | 2 | +0.898 dB | −2.13 dB | +0.0414 | +2.3 % |
| UI | 34 | 30 | 4 | +0.553 dB | −2.02 dB | +0.0227 | −0.4 % |

De las 365 imágenes, 14 las canceló 「Automático」 porque la imagen reducida se clasificó como pixel art (12 ilustraciones, 1 documento y 1 dibujo lineal). En las 120 que no se tocaron, los ajustes de los dos 「Automático」 fueron iguales. Por tratamiento: ½ con pesos para desenfoque y JPEG, 252 imágenes +1.550 dB; ½ para imágenes limpias, 42 imágenes +1.211 dB; ⅔ con pesos para desenfoque y JPEG, 57 imágenes +0.367 dB. En las 18 imágenes en que el 「Automático」 desactivado había elegido DCCI en vez de la restauración aprendida, fue +3.168 dB. Sobre las 1,425 imágenes de validación, la media es +0.324 dB.

**Imágenes grandes (con varios fragmentos).** Las imágenes de los datos simulados son de 240×240, así que solo hay un fragmento de detección, y siempre empieza en el primer píxel de la imagen. Las imágenes reales tienen varios fragmentos y su posición depende del tamaño de la imagen. Para comparar esta vía con la respuesta correcta se rehicieron los originales de validación recortándolos a un tamaño cercano al real (`make_soft_big.py`, 24 originales, lado corto del original blando de 300–528 píxeles y lado largo de 444–960, 2–8 fragmentos, 8 variantes, 368 casos). Cada original se recortó a dos tamaños. Uno es un tamaño en que las posiciones de los fragmentos del método antiguo (reparto uniforme redondeado) son todas pares, y el otro es un tamaño en que se mezclan impares.

| Imágenes ya ampliadas 2× (bicúbica · bilineal · Lanczos · bicúbica JPEG) | Imágenes | Activadas con las posiciones antiguas | Activadas con posiciones múltiplos de 48 |
|---|---|---|---|
| Tamaño con posiciones antiguas todas pares | 96 | 48 | 48 |
| Tamaño con algún impar entre las posiciones antiguas | 88 | 15 | 41 |

Con las posiciones antiguas, en los tamaños con impares se perdían las imágenes ampliadas. La cuadrícula de reducción que se mide dentro del fragmento quedaba un píxel desfasada respecto a la de la imagen, y lo que se pierde al reducir y volver a ampliar se leía como grande ($`\kappa_2`$ de 0.11 pasaba a 0.33 en la imagen de prueba). Con las posiciones en múltiplos de 48, la detección en los dos tamaños se vuelve parecida ([4.28](#428-detección-y-restauración-de-originales-blandos)). Una imagen de 240×240 tiene un único fragmento en la posición 0, así que los resultados de la validación anterior no cambian.

| 368 casos, posiciones múltiplos de 48 | Imágenes tocadas | Mejoran | Empeoran | Ganancia media (las tocadas) | La peor | SSIM | Error de dirección de los bordes |
|---|---|---|---|---|---|---|---|
| Total | 92 | 91 (99 %) | 1 | +2.991 dB | −0.12 dB | +0.2274 | −35.3 % |
| Documento | 22 | 22 | 0 | +0.915 dB | | | |
| Ilustración | 8 | 8 | 0 | +2.412 dB | | | |
| Dibujo lineal | 13 | 13 | 0 | +1.647 dB | | | |
| Cómic | 39 | 39 | 0 | +5.256 dB | | | |
| UI | 10 | 9 | 1 | +0.936 dB | | | |

No se tocaron los 92 originales nítidos (promedio de área y su JPEG), y la media de los 368 casos es +0.748 dB. Los 31 casos que se activaron de nuevo al corregir la posición dieron una media de +3.17 dB y 30 mejoraron. A la inversa, hay 8 casos que con las posiciones antiguas se activaban y con las nuevas se desactivan. Con la decisión antigua, estos 8 habrían ganado una media de +1.22 dB (6 mejoran y 2 empeoran, uno de ellos con +8.19 dB). La decisión cambió porque los fragmentos elegidos son otros, y las imágenes desactivadas quedan igual que la referencia, así que lo único que se pierde es esa ganancia. Las 16 pinturas no se activaron con ninguna de las posiciones.

**Lo que hay que aclarar.**

- Se ha mirado la validación **dos veces**. Después de rechazar la primera regla, se redujeron los tratamientos y se volvió a aprender. La segunda regla no se corrigió tras ver los resultados de la validación. La validación de las imágenes grandes se hizo una vez, tras corregir la posición de los fragmentos.
- En los **logotipos** hay solo 2 originales por grupo, y de las 11 imágenes tocadas mejoran 7 (64 %), así que por sí sola esa clase no llega a 2/3. Lo que más empeoró también es un logotipo (JPEG de un logotipo ligeramente blando, −2.84 dB).
- En **pintura** se tocó 1 imagen y esa 1 empeoró. Las pinceladas son una textura que la red no sabe restaurar, y la regla casi no las toca.
- Las 23 imágenes que empeoraron están en la frontera entre lo nítido y lo blando (gaussiana σ 0.7 · 1.0, bicúbica 1.5×). Aunque la regla es prudente, no separó del todo esa frontera.
- Los originales blandos de los datos simulados son ampliaciones limpias, desenfoque gaussiano y JPEG. Quedan fuera del alcance el desenfoque por falta de enfoque y el temblor de la mano en fotos reales, y las imágenes reducidas y guardadas de nuevo varias veces. En una sola foto real, 「Automático」 no la activó.
- A 4× y en otros factores, 「Automático」 no la activa. La regla de 4× no superó la regla de adopción en la validación, y los demás factores no se midieron.

---

## 10. Puntos fuertes

**Restauración honesta con la información.** En la etapa de restauración no se crean extremos nuevos (límite de celda) y se ajusta el resultado para que, al reducirlo de nuevo, se obtenga el original (consistencia). Las correcciones que van encima solo se añaden en la medida en que el usuario las activa.

**Restauración que ha aprendido, pero no inventa.** La restauración aprendida decide los píxeles nuevos con una pequeña red convolucional (unos 126 000 pesos) entrenada con pares de imagen reducida y original. En los 62 fragmentos de validación del benchmark con imágenes reales quedó por encima del 「Automático」 anterior en +5.75 dB con entrada limpia a 2× (62/62), +3.65 dB con entrada limpia a 4× (62/62) y +2.53 dB con entrada JPEG a 4× (59/62) ([9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)). Solo da el promedio que minimiza el error, así que no dibuja texturas ni letras que no estaban en el original ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado)).

**Un modo automático que conoce el tipo de imagen.** Decide con una clasificación en 9 clases (92.9 %), una exploración de 1.52 billones de configuraciones y mediciones hechas sobre cada imagen. El clasificador de 12 subclases y grupos separa además las imágenes en cuatro grupos de pesos (94.9 % por grupos en la validación cruzada con el material real, [9.14](#914-clasificador-de-subclases-y-grupos)). En pantalla indica en qué se ha basado.

**Restauración selectiva de originales blandos.** Una imagen ya ampliada o empastada se reduce primero al tamaño que realmente contiene y después se restaura con la restauración aprendida. A 2×, 「Automático」 mide la imagen y la activa; en las 1,425 imágenes de validación mejoró el 93 % de las imágenes tocadas y no tocó ni un solo original nítido ([9.16](#916-restauración-de-originales-blandos)).

**Adopción solo por medición.** 「Automático」 solo cambia a la restauración aprendida en las combinaciones que superaron la regla de adopción (subida del PSNR medio · mejora de al menos 2/3 de los fragmentos · caída de SSIM de 0.003 como máximo · error de dirección de los bordes de +10 % como máximo) en los fragmentos de validación del benchmark con imágenes reales. Con una imagen limpia se mide una vez más sobre esa imagen y solo se usa si queda más cerca del original que los ajustes ya fijados. Los valores que no se pueden fijar con cifras (la intensidad de percepción) se fijaron con la evaluación perceptiva ([9.15](#915-evaluación-perceptiva)).

**Restauración completada a la resolución original.** Antes de ampliar se realizan la restauración DCT, que mide el espectro de ruido para eliminarlo, la restauración JPEG, que respeta la tabla de cuantización del archivo, y la deconvolución RL.

**Gráficos con líneas vivas.** El suavizado direccional y el redibujado por distancia con signo producen líneas nítidas sin escalones. En el pixel art, cada submuestra solo elige colores de la paleta original, y los colores nuevos solo aparecen en el antialiasing de los contornos.

**Ajustes del usuario honestos.** Las casillas y los controles deslizantes funcionan exactamente como se eligen (el valor inicial de 「Ampliar por etapas」, que se decide midiendo justo después de abrir una imagen, se describe en [Si elige los ajustes usted mismo](#si-elige-los-ajustes-usted-mismo), en el capítulo 1, y el bloqueo de esta casilla con el núcleo de restauración aprendida, en [3.5](#35-ampliación-por-etapas)). Solo el botón 「Automático」 automatiza, y el indicador se limita a informar del resultado de la medición.

**Sin ataduras de tamaño.** Gracias a la caché de teselas y a la compresión PNG por filas de teselas, se guardan incluso resultados de cientos de millones de píxeles sin cargar en memoria el resultado completo sin comprimir. El factor automático solo elige factores que se pueden procesar hasta el final según el presupuesto de memoria.

**Pantalla = guardado.** Con el mismo núcleo, los mismos márgenes y la misma cuadrícula global, lo que se ve en pantalla es exactamente lo que se guarda. Con la restauración aprendida las costuras entre teselas también son 0, y la versión WebAssembly y la versión JS coinciden bit a bit, de modo que los resultados de los workers, del hilo principal y del guardado son iguales.

**8 bits sin bandas.** Con un tramado determinado por las coordenadas, el indicador de bandas se reduce casi a la mitad, sin alterar los colores exactos, los grises ni las costuras entre teselas.

**Los colores del móvil, tal cual.** Se lee el perfil del original, las fotos Display P3 se procesan en P3 y se guardan con un perfil P3 generado por la propia aplicación y cICP.

**Privacidad y portabilidad.** No hay servidor ni instalación, y la imagen no sale del dispositivo. Hasta los pesos de la restauración aprendida y el núcleo WebAssembly van dentro de un único archivo (unos 3 MB), así que es fácil de conservar y trasladar.

---

## 11. Limitaciones

**No inventa.** No puede recuperar detalles que no quedaron registrados en el original (un solo pelo, letras pequeñas). No dibuja formas verosímiles como un modelo generativo, así que un original muy borroso sigue borroso aunque se amplíe mucho. Con la restauración aprendida ocurre lo mismo, porque donde no se puede saber solo da el promedio ([2.10](#210-un-promedio-aprendido-no-es-un-detalle-inventado)).

**Alcance de la restauración de originales blandos.** 「Automático」 solo activa ⅔ y ½, y solo a 2× de ancho y alto. La regla de 4× no superó la validación y los demás factores no se midieron. Como la regla es prudente, deja tal cual aproximadamente la mitad incluso de las imágenes ampliadas 2×. Las imágenes que se recortaron tras ampliarse y cuya cuadrícula de píxeles queda desfasada respecto al primer píxel de la imagen se leen como nítidas y no se activan. También hubo imágenes que empeoraron en la validación (23 de las 351 tocadas, la peor con −2.84 dB). No se midió la ganancia con tipos de blandura que no están en los datos simulados, como el desenfoque por falta de enfoque o el temblor de la mano en fotos reales. Si se activa directamente en una imagen nítida, se pierden detalles ([9.16](#916-restauración-de-originales-blandos)).

**La restauración de textura es grano.** Ajusta la cantidad de textura, pero la posición y la forma son ruido inventado, así que al subir la intensidad parece ruido. Al 100 %, en pintura se desborda mucho. En ilustración el efecto es pequeño, y en gráficos planos solo mejora aproximadamente la mitad con cualquier intensidad. Solo se recomienda a baja intensidad en fotos y pintura ([9.8](#98-restauración-de-textura)).

**「Percepción」 no añade información.** Vuelve a dibujar de forma más visible los contornos y el contraste que el original contiene, sin crear detalle que no tenía. En imágenes de contornos ya pronunciados, como dibujo lineal, documentos, UI y logotipos, mejora poco más de la mitad de los casos (20/35). Un resultado borroso, como el de un original diminuto muy ampliado, sigue borroso con 「Percepción」 ([9.10](#910-nitidez-percibida)). En documentos a 4× aclara 2–4 niveles el fondo que rodea las letras. Es un cambio dentro del rango del entorno, pero sobre un fondo uniforme se ve como una banda. No se ha probado a reducir el término de contraste local en los fondos planos.

**La restauración aprendida acierta más en las condiciones con las que se entrenó.** Los pesos para imágenes limpias se entrenaron con imágenes reducidas con el promedio de área en luz lineal, y los de JPEG con imágenes a las que además se añadió desenfoque (σ hasta 0.9) y compresión JPEG (calidad 55–98). Fuera de estas condiciones la ganancia puede reducirse o invertirse. Una imagen que originalmente era JPEG y se volvió a guardar como PNG recibe los pesos para imágenes limpias. Se intentó distinguirlas por el contraste de la cuadrícula de 8 píxeles, pero las distribuciones se solapaban, con una mediana de 1.004 en imágenes limpias · 1.089 en JPEG 85. Para los WebP, AVIF y HEIC con compresión con pérdida no hay pesos que hayan aprendido esos artefactos, así que 「Automático」 no usa la restauración aprendida. La intensidad del desenfoque no se pasa como entrada, y por eso en la condición del benchmark (desenfoque σ 0.6 · JPEG 85) se ceden 0.34 dB frente al modelo entrenado solo con esa condición (+2.87 dB frente a +2.53 dB, [9.12](#912-restauración-aprendida-decisiones-de-diseño)). No se ha probado a pasar como condición la estimación de desenfoque de la aplicación. El promedio de 8 orientaciones tarda ocho veces más.

**Factor automático e imágenes limpias.** Con el factor automático, 「Automático」 comprueba primero, para cada factor, el presupuesto de los ajustes del motor. Si el archivo es JPEG y ese factor es una combinación adoptada, cuando los ajustes del motor no quedan garantizados lo comprueba una vez más con el presupuesto de los ajustes de la restauración aprendida y, si queda garantizado, elige ese factor. Si se elige un factor en el que solo están garantizados los ajustes del motor, la restauración aprendida no se usa ([3.7](#37-factor-automático)). Con una imagen limpia, el factor se elige primero con el presupuesto de los ajustes del motor y después se mide la restauración aprendida y se cambia, porque si se usa o no la restauración aprendida con una imagen limpia solo se sabe midiéndola en esa imagen. Por eso, con imágenes limpias, el presupuesto contado al elegir el factor puede diferir del de los ajustes que realmente se usan.

**Límites de la evaluación perceptiva.** Los evaluadores no son personas, sino modelos de lenguaje que ven imágenes. En la evaluación a 4×, la confianza 「baja」(낮음) fue del 65 % y el sesgo de posición fue grande (68 % para la posición C en las hojas de cuatro posiciones). Los candidatos se repartieron por igual entre las posiciones y los votos se corrigieron por posición, pero dentro de cada grupo la diferencia entre el primero y el segundo ronda un error típico. La evaluación solo se hizo a 2 y 4× con entrada limpia, y los fragmentos son los 24 de exploración (a 4×, los 16 que aprobaron la ronda 1). A otros factores y a la entrada JPEG se traslada la misma configuración. No se evaluó ningún candidato con solo la eliminación de la cuadrícula de celdas activada ([9.15](#915-evaluación-perceptiva)).

**El clasificador de 9 clases y las imágenes reales.** El clasificador de 9 clases ve como fotografía la mayoría de las pinturas, dibujos y grabados reales (exactitud de 9 clases del 46.5 % en el material real). Los preajustes y los valores explorados están ajustados a esa decisión, así que si solo se cambia el clasificador el resultado empeora (media de −0.403 dB en los 248 casos de validación). Para cambiarlo habría que reajustar a la vez los preajustes ([9.14](#914-clasificador-de-subclases-y-grupos)).

**Logotipo y cómic solo con entradas JPEG.** Al volver a medir las entradas limpias no superaron la regla de adopción, así que con entradas limpias como PNG no se usan los valores explorados de restauración a gran escala. Una imagen que originalmente era JPEG y se volvió a guardar como PNG se considera entrada limpia aunque tenga artefactos JPEG. Los logotipos y cómics limpios también pueden usar la restauración aprendida, midiéndola en esa imagen, si la combinación es una de las que la adoptan ([3.6](#36-automático)).

**Ilustración no adoptada.** Los resultados son contradictorios según las condiciones, así que no se usan los valores explorados de restauración a gran escala. Queda margen para revisarla con otras degradaciones (ruido fuerte, otros desenfoques, originales nítidos de partida) y con imágenes más grandes.

**Ámbito de la exploración.** La exploración se basa en fragmentos pequeños (entrada de 64 px) y 3 imágenes por clase. La cantidad de enfoque, la sobreoscilación y otros parámetros tendían a pegarse al extremo del rango, y al ampliar el rango la mejora no pasó de +0.1 dB.

**Factor automático que solo mira la memoria.** No hay límite de tiempo de procesamiento. A 8×, el resultado tiene cientos de megapíxeles. El presupuesto de memoria es una estimación de la memoria del dispositivo, así que la 「Garantía」(보장) se refiere a este presupuesto, porque el navegador no informa con exactitud de la memoria libre.

**Gradación de entradas de 8 bits.** La entrada se lee en 8 bits a través del lienzo del navegador. El tramado y el guardado en 16 bits solo conservan los valores intermedios que la ampliación crea; no eliminan las bandas que ya había en el original (sobre todo a 1× o en superficies muy planas). Si se desactiva el tramado, el guardado en 8 bits es un simple redondeo y las bandas se ensanchan tanto como el factor.

**Gestión del color.** La gama amplia solo se conserva hasta Display P3. Los originales con colores fuera de P3, como Adobe RGB, BT.2020 o ProPhoto, se comprimen dentro de P3, y el PNG guardado lleva un perfil P3. Esto se debe a que el lienzo solo ofrece sRGB y Display P3 como espacios de color de trabajo. Aun así, la compresión es menor que si se leyera en sRGB (en superficie CIE xy del triángulo BT.2020, sRGB cubre el 53 % y P3 el 72 %). Conservar el perfil original tal cual exigiría leer sin conversión de color, procesar en esa codificación y volver a adjuntar el perfil, así que queda como función aparte. Los navegadores que no admiten lienzos P3 (por ejemplo, Firefox actualmente) leen en sRGB como antes. Las imágenes pegadas se consideran siempre sRGB. Si un AVIF guarda la información de color solo dentro del flujo de bits AV1 (cabecera de secuencia), sin caja `colr`, no se lee y se considera sRGB (los codificadores habituales, como libavif, escriben `colr`). Los navegadores sin `DecompressionStream` (Safari 15.2–16.3) no pueden descomprimir el perfil iCCP comprimido de PNG, así que los PNG que indican gama amplia solo con iCCP, sin cICP, se consideran sRGB. El análisis de 「Automático」 (clasificación, mediciones de detalle, color automático) recibe del navegador también las imágenes P3 como valores sRGB, de modo que se mantiene la referencia sRGB con la que se entrenó el clasificador. La vía de guardado desde lienzo de los navegadores sin compresión en flujo no adjunta directamente el perfil P3.

**Supuesto de tasa de compresión.** El factor automático cuenta la tasa de compresión del PNG guardado como el máximo medido por factor en 47 imágenes del conjunto de datos más un margen del 10 % (en 16 bits con textura activada, 0.934 × 1.1, el 102 % del tamaño sin comprimir). Las imágenes con mucho más ruido que esas 47 se comprimen menos de lo supuesto, así que incluso con un factor 「Garantía」 podría faltar memoria durante el guardado. La tasa de compresión se midió en resultados generados con los preajustes del motor y los valores explorados de restauración a gran escala, y no en resultados de la restauración aprendida. La 「Garantía」 de los ajustes de la restauración aprendida traslada la misma tasa de compresión.

**Datos ausentes.** La caché RGBA para entrenar el clasificador (unos 1.3 GB) y los datos del experimento de cuadrícula DCCI (unos 1.3 GB) no están en el repositorio por su tamaño. Ambos se pueden regenerar a partir de los originales de `data/ds`. El material de la restauración aprendida (`data/learn`) también está fuera del repositorio ([9.2](#92-datos)).

---

## 12. Registro de cambios

### v1.4.3 — Instalación y actualizaciones

- El botón de actualización de la esquina superior derecha abre la página de instalación y actualización en una pestaña nueva. En la primera instalación podrás volver a la aplicación cuando se hayan descargado todos los archivos necesarios.

### v1.4.2 — Corrección: cálculo sin fin al ver resultados grandes

- **El cálculo termina aunque haya más teselas visibles de las que caben en la caché.** Al ver un resultado grande ajustado a la ventana y moverlo un poco, las teselas recién calculadas expulsaban a otras visibles, que se volvían a calcular, una y otra vez. Ahora solo se calculan las que caben juntas en la caché y el cálculo se detiene. En una prueba con 20 teselas visibles, 239 cálculos bajaron a 5.
- **Se corrigió la estimación de memoria de la restauración aprendida a 6, 8 y 12×, que era demasiado alta.** Con el factor automático, a veces no se usaba la restauración aprendida porque no se garantizaba el renderizado, aunque la imagen cabía de sobra.
- **El tiempo estimado se da solo a partir de una velocidad medida en las mismas condiciones.** Tras procesar con un núcleo rápido y cambiar a la restauración aprendida, la estimación salía varias veces más corta. Ahora aparece solo si coinciden el núcleo, el factor y el promedio de direcciones.
- Al guardar como PNG, la barra de progreso avanza con cada tesela. Cuando 「Automático」 ha elegido la restauración aprendida, ya no se hace la medición de 「Ampliar por etapas」, que no se usaría.
- Los resultados de restauración aprendida traídos con 「Guardar y actualizar」 se pueden seguir dibujando y guardando en una versión cuyos pesos hayan cambiado.
- Los resultados de la ampliación son idénticos byte a byte a los de v1.4.1.

### v1.4.1 — Correcciones: transparencia tenue y ajustes cambiados durante 「Automático」

- **La transparencia tenue ya no se vuelve negra.** Al ampliar con la restauración aprendida, las zonas formadas solo por alfa inferior a 24/255 (halos y sombras suaves) perdían el color y salían negras. El blanco con alfa 13 salía negro. Ahora, si no hay color cercano que tomar, la zona conserva el suyo.
- **Se conservan los ajustes cambiados mientras 「Automático」 mide.** Si se cambiaba el factor o el objetivo mientras se comparaba una imagen limpia con la restauración aprendida, al terminar la medición volvían los valores anteriores. Ahora los ajustes ajenos a la comparación, como el objetivo o el tramado, se dejan como están, y si se cambió un ajuste que se estaba comparando, como el factor o el núcleo, esa medición no se aplica.
- Los resultados de las imágenes opacas son idénticos byte a byte a los de v1.4.0.

### v1.4.0 — Restauración aprendida, promedio de orientaciones, evaluación perceptiva

- **Restauración aprendida (nuevo núcleo de reconstrucción).** Una pequeña red convolucional (siete capas de convolución 3×3, 48 canales, unos 126 000 pesos), entrenada con pares de imagen reducida y original, decide los píxeles nuevos. Se usa eligiendo el núcleo 「Restauración aprendida · red neuronal pequeña (base 2, 3 y 4×)」 o con el preajuste 「Restauración aprendida · red neuronal pequeña」. Al incluir en el archivo cuatro juegos de pesos (2 y 4× × para imágenes limpias y para JPEG) y el núcleo WebAssembly, el archivo pasa a ocupar unos 3 MB. 3× se obtiene reduciendo el resultado de la red de 4× con el promedio de área en luz lineal, y los factores por encima de 4× ampliando el resultado de 4× con Catmull-Rom. En los 62 fragmentos de validación del benchmark con imágenes reales, frente al 「Automático」 de v1.3.1, da +5.75 dB con entrada limpia a 2× (62/62), +3.65 dB con entrada limpia a 4× (62/62) y +2.53 dB con entrada JPEG a 4× (59/62) ([4.22](#422-restauración-aprendida-pequeña-red-convolucional), [9.11](#911-restauración-aprendida-benchmark-con-imágenes-reales)).
- **Núcleo WebAssembly.** La convolución se calcula con WebAssembly SIMD. Coincide bit a bit con la versión JS, y la velocidad con un núcleo de CPU subió de 0.2–0.5 a 3–16 GMAC/s. Los navegadores sin WebAssembly SIMD dan el mismo resultado con la versión JS ([8. Optimización](#8-optimización)).
- **Promedio de orientaciones.** La entrada se pasa por la red varias veces, volteada y transpuesta, y se promedia. Se elige entre 「1 orientación (rápido)」, 「4 orientaciones (volteos · 4× de tiempo)」(4방향 (뒤집기 · 4배 시간)) y 「8 orientaciones (lo más preciso · 8× de tiempo)」(8방향 (가장 정확 · 8배 시간)), y por defecto son 8. En los 62 fragmentos de validación con entrada JPEG a 4×, frente a 1 orientación, 4 orientaciones dan +0.206 dB (62/62) y 8 orientaciones +0.252 dB (62/62). Los preajustes y 「Automático」 no cambian este valor ([4.23](#423-promedio-de-orientaciones)).
- **Ajuste al gris.** En las celdas cuyo campo receptivo es todo gris, el resultado también se deja gris. La diferencia entre canales con entradas grises, que era de hasta 8 niveles con la red de 2× · hasta 18 niveles con la de 4×, pasa a ser 0 ([4.24](#424-ajuste-al-gris)).
- **Eliminación de la cuadrícula de celdas.** El mosaico tenue del tamaño del píxel del original que queda en el resultado de la restauración aprendida solo se elimina cuando el objetivo es 「Percepción」 y la intensidad de percepción es mayor que 0 %. En los 62 fragmentos de validación con entrada JPEG a 4×, el indicador de cuadrícula baja de 1.42 a 1.15 (bicúbica 1.18) y el PSNR cambia −0.02 dB (valores medidos con los pesos de 4× para JPEG de cuando se diseñó, [4.25](#425-eliminación-de-la-cuadrícula-de-celdas), [9.13](#913-ajuste-al-gris-y-eliminación-de-la-cuadrícula-de-celdas)).
- **Adopción de la restauración aprendida por 「Automático」.** 「Automático」 elige la restauración aprendida en las 69 combinaciones que superaron la regla de adopción en los fragmentos de validación (a 2, 3 y 4×, las ocho clases, todas salvo pixel art; a 6 y 8×, 21 combinaciones). Con archivos JPEG se sigue la tabla, y con imágenes en formatos sin pérdida (PNG · BMP · GIF) solo se usa si al medirla en esa imagen resulta mejor. No se usa con WebP · AVIF · HEIC con compresión con pérdida. El factor automático, si el archivo es JPEG y la combinación está adoptada, vuelve a comprobar con la memoria de los ajustes de la restauración aprendida los factores que no quedan garantizados con los ajustes del motor. El resultado de 「Automático」 difiere del de v1.3.1 en las combinaciones en que se adopta la restauración aprendida ([4.27](#427-adopción-de-la-restauración-aprendida-por-automático-y-configuración-de-percepción)).
- **Clasificador de 12 subclases y grupos.** Con las mismas 27 características del clasificador de 9 clases distingue 12 subclases y, sumando las probabilidades, fija cuatro grupos de pesos (imágenes naturales · gráficos vectoriales · texto y pantallas · cómic). En la validación cruzada con el material real, 94.9 % por grupos, y 97.8 % mirando solo las muestras con confianza de 0.7 o más. La decisión de 9 clases sigue siendo la del clasificador anterior, porque al cambiarla la vía del motor empeoraba una media de −0.403 dB. Como en esta versión solo van incluidos cuatro juegos de pesos generales, el grupo sirve hoy para elegir la configuración de percepción ([4.26](#426-clasificador-de-12-subclases-y-grupos), [9.14](#914-clasificador-de-subclases-y-grupos)).
- **Evaluación perceptiva y configuración de percepción.** La intensidad que se añade sobre la restauración aprendida en 「Percepción」 se fijó con una evaluación. La hacen en tres rondas 9 → 31 → 11 evaluadores (modelos de lenguaje que ven imágenes). En la ronda 1 a 2×, los candidatos basados en la restauración aprendida tuvieron un 91–100 % de votos de aprobado, y los basados en el motor un 26–28 %. A 4×, los porcentajes de votos corregidos fueron precisión 36 % · percepción 50 % 28 % · percepción 100 % 17 % · percepción 150 % 17 % (en número de votos antes de corregir, 31 % · 27 % · 21 % · 21 %), y de los grupos solo en cómic quedó primera la percepción al 50 %. Por eso, cuando 「Automático」 elige la restauración aprendida en 「Percepción」, ajusta la intensidad de percepción a 0 % para imágenes naturales · gráficos vectoriales · texto y pantallas y a 50 % para cómic, y la deja en 0 % si la confianza del grupo es inferior a 0.7 ([9.15](#915-evaluación-perceptiva)).
- **Intensidad de percepción 0–150 %.** El rango se amplió desde 25–150 %. 0 % significa que no se añade el procesamiento de percepción, y el resultado es igual que en 「Precisión」.
- **Restauración de originales blandos.** Una imagen ya ampliada una vez, una captura de una pantalla ampliada o una imagen empastada se reduce primero al tamaño que realmente contiene (⅔ · ½ · ⅓ · ¼) y después se restaura con la restauración aprendida. La imagen reducida es nítida a nivel de píxel y vuelve a encajar con las condiciones con que aprendió la red. Se fija para cada imagen por separado y por defecto está desactivada. 「Sin reducir」 no reduce y solo usa los pesos de desenfoque y JPEG ([2.11](#211-el-punto-de-partida-es-lo-que-contiene-la-imagen-no-el-número-de-píxeles), [3.11](#311-restauración-de-originales-blandos)).
- **Detección de originales blandos en 「Automático」.** A 2×, 「Automático」 mide la imagen (razón de octavas, prueba de restauración) y activa ⅔ o ½. En las 1,425 imágenes de validación, de las 365 tocadas mejoraron 340 (93 %) (ganancia media de las tocadas +1.35 dB) y no tocó los originales nítidos. Si se vuelve a medir con todo el flujo de 「Automático」, son 326 de las 351 tocadas, con una media de +1.32 dB. En otros factores solo avisa con 「Parece un original blando」 ([4.28](#428-detección-y-restauración-de-originales-blandos), [9.16](#916-restauración-de-originales-blandos)).
- **Corregido (un problema que ya existía en v1.3.1).** Al reutilizar el original preparado con otro factor, el radio automático del enfoque se quedaba con el valor del factor anterior (solo cambia, hasta 1 nivel, el caso reutilizado, y el resultado de la primera pasada coincide byte a byte con la versión de referencia). También se corrigió que en 「Precisión」 se viera la fila de intensidad de percepción.
- **Benchmark con imágenes reales y pruebas.** Con 124 fragmentos de 384×384 tomados de material CC0 y de dominio público (8 de exploración y 8 de validación por clase; 7 y 7 en UI y cómic) se miden 2, 3 y 4× × entrada limpia y entrada JPEG; 6 y 8× se miden con 80 fragmentos de cinco clases, y la prueba de robustez con tres condiciones JPEG. Se añadieron cuatro pruebas (`cnn_engine.js` ✓ 46, `cnn_browser.js`, `e2e_auto_cnn.js`, `research/wasm/bench_conv.js`, [9.1](#91-invariantes)).

### v1.3.1 — B-spline en lugar de la interpolación del navegador para el original

- Al ampliar el original en pantalla (una imagen recién abierta, el lado izquierdo de Comparar con el original y el relleno antes de calcular los mosaicos), la aplicación lo amplía por sí misma con una B-spline cúbica (B=1, C=0, la más suave de las cúbicas, sin ringing) en lugar de la interpolación del navegador. No se ven escalones de píxel. En un tablero blanco y negro, los valores en pantalla coinciden con una B-spline calculada aparte con un margen de un nivel. Al arrastrar, la imagen calculada se desplaza y se reutiliza.
- El resultado muestra sus propios píxeles tal cual (vecino más cercano) al ampliar, y solo se suaviza al alejar.
- En pantallas con relación de píxeles 3× el lienzo se dibuja 1:1 con los píxeles de la pantalla, así que el navegador ya no lo difumina al estirarlo.
- Los cálculos y los archivos guardados son idénticos a los de la v1.3.0.

### v1.3.0 — Ayuda, manual y artículo para desarrolladores

- Tres documentos separados: **Ayuda** (`help.html`, guía en lenguaje sencillo y preguntas frecuentes), **Manual** (`instruction.html`, cada elemento de pantalla, ajuste, guardado, memoria, atajo y solución de problemas) y **Artículo para desarrolladores** (`paper.html`, el original coreano de este README, con fórmulas en MathML). Las pestañas de arriba cambian entre ellos y el marcador de pestaña se desplaza como un resorte.
- Un pequeño botón **?** en el extremo derecho de la barra superior de la aplicación (la tecla <kbd>?</kbd> hace lo mismo). Abre la ayuda en una pestaña nueva, así que las imágenes cargadas en la aplicación se quedan. Para que la barra siga en una línea con el botón nuevo, los botones muestran solo su icono a 640 px o menos y el espaciado se reduce a 500 px o menos.
- Se corrige la posición del panel de ajustes, descrita por error como «la derecha de la pantalla», a la izquierda.

### v1.2.2 — Ajustes de 「Automático」 y los botones

- Al pulsar 「Automático」 en la fila del factor, el factor pasa ahora de inmediato al mayor garantizado con los ajustes actuales (antes solo cambiaba al pulsar el botón 「Automático」). El botón 「Automático」 sigue buscando de nuevo con los ajustes propios de cada factor.
- En 「Objetivo」, el marcador detrás de 「Precisión」 y 「Percepción」 se desliza ahora hacia la opción pulsada como un resorte (se pasa una vez y se detiene en unos 0,5 s; con movimiento reducido se mueve al instante). Al pulsar otro factor se desactiva 「Automático」.
- Al pulsar 「Automático」, un naranja más oscuro llena ahora el botón de izquierda a derecha para mostrar el avance. Llega al 100 % 0,7 s después de terminar el análisis y las mediciones, y **Ejecutar ampliación** queda desactivado hasta entonces (para que no se pulse justo al terminar). Si después de 「Automático」 eliges tú un preajuste, se avisa de que 「Automático」 se ha desactivado y la medición que siguiera en curso se detiene para no sobrescribir esa elección.

### v1.2.1 — Nombre y versión visibles

- El título de la aplicación pasa a ser **Upscaly: 무손실 지향 확대기** (Upscaly: ampliador de imágenes que aspira a no perder información), y la versión (v1.2.1) aparece junto al nombre en la barra superior. En pantallas estrechas (720 px o menos) solo se muestran «Upscaly» y la versión.
- Los cálculos y los archivos guardados son idénticos a los de la v1.2.0.

### v1.2.0 — Dos objetivos: precisión y percepción

- **「Objetivo: Precisión · Percepción」.** Por defecto, 「Precisión」 amplía lo más cerca del original como antes (la salida es idéntica byte a byte a la v1.1.1). 「Percepción」 lleva la pendiente de los contornos y el contraste local al nivel de la referencia para verse más nítido. Nunca supera el rango de brillo del entorno, así que no aparecen bordes blancos. En 70 casos de validación, el error frente a la referencia bajó de 0.600 a 0.505, con ruido en zonas planas ×1.05 y PSNR −0.12 dB ([2.9](#29-precisión-y-percepción-son-objetivos-distintos), [9.10](#910-nitidez-percibida)).
- Intensidad de percepción 25–150 %; los preajustes y 「Automático」 no cambian esta elección. El factor automático cuenta el margen, la memoria y la razón de compresión del PNG guardado en 「Percepción」.

### v1.1.1 — Corrección de los problemas detectados en la revisión de código

- **Imágenes transparentes ampliadas por etapas.** En las etapas intermedias, el alfa pasa por los mismos pesos direccionales, límite de celda y enfoque entre etapas que el color. En DCCI 4×, el error de color de los bordes semitransparentes bajó de un máximo de 19–38 niveles a 1–4 niveles, y desaparecieron las costuras entre teselas (hasta 206 niveles) del preajuste de logotipo a 4×.
- **Valor inicial de 「Ampliar por etapas」.** Si antes de que termine la medición posterior a abrir la imagen se cambia la casilla o se pulsa 「Automático」, la medición que termine tarde no sobrescribe esa elección.
- **Comprobación de lienzo en blanco.** Si el lienzo del original es totalmente transparente, se lee el original directamente por fragmentos para ver si hay píxeles visibles, y el guardado desde lienzo busca un píxel visible en el resultado y comprueba esa posición. Se detecta el límite del lienzo incluso en imágenes cuya esquina inferior derecha es transparente de por sí o en las que solo se ve un punto.
- **Colores claros en la restauración de textura.** La relación de aclarado se limita al margen del canal mayor, de modo que el tono de los colores claros y saturados no cambia. En consecuencia se reajustó la constante (5.915 → 6.256) y se volvió a medir corrigiendo la medición para que use las mismas condiciones que 「Automático」. También se corrigió que en el modo gamma, con 「Calcular en luz lineal」 desactivado, la textura se desbordara 1.8 veces.
- **Detección de gama.** Aunque haya metadatos o cajas de más de 2 MB antes de la información de color (XMP extendido en JPEG, chunks de texto en PNG, mdat de AVIF antes de meta), se siguen las cabeceras para encontrarla. En AVIF se mira la información de color (colr) asociada a la imagen principal, no a miniaturas ni imágenes auxiliares; en PNG se mira primero cICP sea cual sea el orden de los chunks, pero si los primarios son no especificados (2), se decide por el perfil iCCP. Los archivos de gama amplia se leen con un `<img>` de Data URL aunque la Blob URL esté bloqueada, para conservar el color.
- **Presupuesto tras 「Automático」.** 「Automático」 aplica, empezando por los factores grandes, los ajustes de 「Automático」 de cada factor y elige el primero que queda garantizado. Ya no ocurre que con vecino más próximo y textura activada eligiera 8× para 1200×900 y faltara memoria para preparar el original. Tampoco ocurre ya que se quedara en un factor menor cuando los ajustes se dividían en baratos y caros según el factor (imagen de UI de 4000×3000, factor actual 1.25×, ampliación por etapas en tres etapas: 「Sin garantía」 → 2×).
- **Cálculo de memoria del factor automático.** Se cuentan el PNG comprimido que se acumula durante el guardado (tasa de compresión máxima por factor medida ampliando 47 imágenes del conjunto de datos de 1.1 a 4×, más un margen del 10 %) y los demás originales preparados que quedan en la caché. Por eso, con fotos grandes el factor elegido puede bajar (con un presupuesto de 600 MB, 4000×3000 pasa de 4× a 2×). Al cambiar la profundidad de bits de guardado o la textura, también se recalcula el aviso.

### v1.1.0 — 8 bits sin bandas, colores del móvil, restauración de textura, nueva validación de logotipos

- **Tramado de 8 bits (activado por defecto).** Al convertir a 8 bits se mezcla un tramado fino determinado por las coordenadas, lo que reduce las bandas de los degradados muy ampliados (indicador de bandas −44 %). Se puede desactivar con la casilla 「Tramado de 8 bits」(8비트 디더링). La salida de 16 bits es idéntica byte a byte a la de v1.0.0.
- **Conservación de Display P3.** Si el perfil de color del archivo original es más amplio que sRGB, se lee con un lienzo P3, la pantalla también se dibuja en P3 y el PNG guardado lleva un perfil Display P3 (cICP, iCCP). Los rojos y verdes P3 ya no se comprimen como antes.
- **Restauración de textura (desactivada por defecto).** Se añadió un control deslizante que añade la textura fina perdida según la intensidad de textura del original. Se recomienda 20–30 % para fotos y pintura.
- **Nueva validación de logotipo y cómic.** Se corrigió el error de la validación con entradas limpias y se volvió a medir. Ahora logotipo usa los valores explorados de restauración a gran escala con entradas JPEG, y cómic solo los usa con entradas JPEG.
- El README se reescribió en formato de artículo.

### v1.0.0 — Primera versión trasladada a Claude Code

- El proyecto, que se desarrollaba en local con Claude, se trasladó al repositorio. Se subieron tal cual la aplicación (`upscaler.html`), la versión de referencia, las pruebas, los scripts y resultados de investigación y los datos (567 originales, fragmentos de exploración).
- Los resultados de conversión son idénticos byte a byte a los de la versión de referencia en 134 combinaciones.

---

## 13. Referencias

1. D. Zhou, X. Shen, W. Dong. "Image zooming using directional cubic convolution interpolation." *IET Image Processing* 6(6), 2012.
2. R. Keys. "Cubic convolution interpolation for digital image processing." *IEEE Trans. ASSP* 29(6), 1981.
3. D. P. Mitchell, A. N. Netravali. "Reconstruction filters in computer graphics." *SIGGRAPH* 1988.
4. C. E. Duchon. "Lanczos filtering in one and two dimensions." *J. Applied Meteorology* 18(8), 1979.
5. W. H. Richardson. "Bayesian-based iterative method of image restoration." *JOSA* 62(1), 1972.
6. L. B. Lucy. "An iterative technique for the rectification of observed distributions." *Astronomical Journal* 79, 1974.
7. C. Tomasi, R. Manduchi. "Bilateral filtering for gray and color images." *ICCV* 1998.
8. K. Dabov, A. Foi, V. Katkovnik, K. Egiazarian. "Image denoising by sparse 3-D transform-domain collaborative filtering." *IEEE TIP* 16(8), 2007.
9. A. Zakhor. "Iterative procedures for reduction of blocking effects in transform image coding." *IEEE TCSVT* 2(1), 1992.
10. Y. Yang, N. P. Galatsanos, A. K. Katsaggelos. "Regularized reconstruction to reduce blocking artifacts of block discrete cosine transform compressed images." *IEEE TCSVT* 3(6), 1993.
11. K. He, J. Sun, X. Tang. "Guided image filtering." *IEEE TPAMI* 35(6), 2013.
12. J. Immerkær. "Fast noise variance estimation." *CVIU* 64(2), 1996.
13. V. A. Marchenko, L. A. Pastur. "Distribution of eigenvalues for some sets of random matrices." *Mat. Sbornik* 72(4), 1967.
14. J. Bigün, G. H. Granlund. "Optimal orientation detection of linear symmetry." *ICCV* 1987.
15. R. Achanta, S. Hemami, F. Estrada, S. Süsstrunk. "Frequency-tuned salient region detection." *CVPR* 2009.
16. Z. Wang, A. C. Bovik, H. R. Sheikh, E. P. Simoncelli. "Image quality assessment: from error visibility to structural similarity." *IEEE TIP* 13(4), 2004.
17. G. D. Finlayson, E. Trezzi. "Shades of gray and colour constancy." *Color and Imaging Conference* 2004.
18. J. van de Weijer, T. Gevers, A. Gijsenij. "Edge-based color constancy." *IEEE TIP* 16(9), 2007.
19. H. H. Bauschke, J. M. Borwein. "On projection algorithms for solving convex feasibility problems." *SIAM Review* 38(3), 1996.
20. L. H. Thomas. "Elliptic problems in linear difference equations over a network." Watson Sci. Comput. Lab. Report, Columbia University, 1949.
21. I. Kutskir. "Fastest Gaussian blur (in linear time)." 2013. Entrada de blog.
22. IEC 61966-2-1:1999. Multimedia systems and equipment — Colour measurement and management — Part 2-1: Default RGB colour space — sRGB.
23. J. Jimenez. "Next generation post processing in Call of Duty: Advanced Warfare." Ponencia en SIGGRAPH 2014 Advances in Real-Time Rendering. (Ruido de gradiente entrelazado)
24. D. J. Field. "Relations between the statistics of natural images and the response properties of cortical cells." *JOSA A* 4(12), 1987.
25. A. van der Schaaf, J. H. van Hateren. "Modelling the power spectra of natural images: statistics and information." *Vision Research* 36(17), 1996.
26. International Color Consortium. "ICC.1:2022 Image technology colour management — Architecture, profile format, and data structure." 2022.
27. W3C. "Portable Network Graphics (PNG) Specification (Third Edition)." 2025. (Chunk cICP)
28. SMPTE EG 432-1:2010. Digital Source Processing — Color Processing for D-Cinema. (Primarios P3)
29. R. A. Ulichney. *Digital Halftoning*. MIT Press, 1987.
30. W. Shi, J. Caballero, F. Huszár, J. Totz, A. P. Aitken, R. Bishop, D. Rueckert, Z. Wang. "Real-time single image and video super-resolution using an efficient sub-pixel convolutional neural network." *CVPR* 2016. (Reordenación de píxeles)
31. C. Dong, C. C. Loy, X. Tang. "Accelerating the super-resolution convolutional neural network." *ECCV* 2016.
32. K. He, X. Zhang, S. Ren, J. Sun. "Delving deep into rectifiers: Surpassing human-level performance on ImageNet classification." *ICCV* 2015. (PReLU)
33. P. Charbonnier, L. Blanc-Féraud, G. Aubert, M. Barlaud. "Two deterministic half-quadratic regularization algorithms for computed imaging." *ICIP* 1994. (Pérdida Charbonnier)
34. R. Timofte, R. Rothe, L. Van Gool. "Seven ways to improve example-based single image super resolution." *CVPR* 2016. (Promedio de volteos y transposiciones)
35. Y. Romano, J. Isidoro, P. Milanfar. "RAISR: Rapid and accurate image super resolution." *IEEE Trans. Computational Imaging* 3(1), 2017.
36. W3C. "WebAssembly Core Specification, Version 2.0." (SIMD de ancho fijo)
