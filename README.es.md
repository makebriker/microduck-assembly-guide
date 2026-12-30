# Microduck HD-1910: guía de montaje en imágenes

Montaje paso a paso del robot pato Microduck con 15 servos Feetech HD-1910: patas, torso, cuello y cabeza. Cada servo está numerado y se muestran todos los cables y tornillos.

Idioma: [English](README.md) · [Deutsch](README.de.md) · **Español** · [日本語](README.ja.md) · [Русский](README.ru.md) · [简体中文](README.zh.md)

[Versión 3D giratoria](https://makebriker.github.io/microduck-assembly-guide/#es) · [PDF para imprimir](pdf/microduck-hd1910-es.pdf)

> Traducción automática, aún sin revisar por un hablante nativo. Si algo no está claro, vale el texto en inglés.

> **Todavía no lo hemos montado con piezas reales: UNVERIFIED (sin verificar).** Las posiciones salen de los archivos 3D. El orden sigue las fotos de kissqy de un pato HD-1910 real y la guía de kryakva. Los cables, las placas y la batería están dibujados de forma aproximada.

![Microduck HD-1910](img/cover.webp)

**Número amarillo** = servo con el que trabajas ahora. **Número blanco** = servo ya montado. **Número con borde discontinuo** = servo oculto tras otras piezas. **Rojo** = tornillos. **Magenta** = cables. **◎** = rodamiento. **⎯** = cable de servo. **✓** = cómo queda al terminar. Izquierda y derecha son las del propio pato.

## Contenido

- <a href="#S">**Preparar los servos**</a>: <a href="#S1">S1</a> <a href="#S2">S2</a> <a href="#S3">S3</a> <a href="#S4">S4</a> <a href="#S5">S5</a> <a href="#S6">S6</a> <a href="#S7">S7</a> <a href="#S8">S8</a>
- <a href="#R">**Pata derecha**</a>: <a href="#R1">R1</a> <a href="#R2">R2</a> <a href="#R3">R3</a> <a href="#R4">R4</a> <a href="#R5">R5</a> <a href="#R6">R6</a> <a href="#R7">R7</a>
- <a href="#L">**Pata izquierda**</a>: <a href="#L1">L1</a> <a href="#L2">L2</a> <a href="#L3">L3</a> <a href="#L4">L4</a> <a href="#L5">L5</a> <a href="#L6">L6</a> <a href="#L7">L7</a>
- <a href="#T">**Torso y caderas**</a>: <a href="#T1">T1</a> <a href="#T2">T2</a> <a href="#T3">T3</a> <a href="#T4">T4</a> <a href="#T5">T5</a> <a href="#T6">T6</a> <a href="#T7">T7</a> <a href="#T8">T8</a> <a href="#T9">T9</a> <a href="#T10">T10</a> <a href="#T11">T11</a>
- <a href="#H">**Cuello y cabeza**</a>: <a href="#H1">H1</a> <a href="#H2">H2</a> <a href="#H3">H3</a> <a href="#H4">H4</a> <a href="#H5">H5</a> <a href="#H6">H6</a> <a href="#H7">H7</a> <a href="#H8">H8</a> <a href="#H9">H9</a> <a href="#H10">H10</a> <a href="#H11">H11</a> <a href="#H12">H12</a> <a href="#H13">H13</a>

## Números de los servos

![10–14, 20–24, 30–34](img/servo-map.webp)

Asigna el número a los servos **de uno en uno**, pégales una etiqueta y céntralos en **2048** antes de montar. Nunca escribas un número si dos servos con el mismo número comparten el cable. Los pasos S1–S8 muestran cómo.

| Servo | Articulación | El plato apunta |
|---|---|---|
| **10** | cadera derecha, giro | hacia abajo |
| **11** | cadera derecha, lateral | hacia delante |
| **12** | cadera derecha, adelante/atrás | hacia el centro del pato |
| **13** | rodilla derecha | hacia el centro del pato |
| **14** | tobillo derecho | hacia fuera |
| **20** | cadera izquierda, giro | hacia abajo |
| **21** | cadera izquierda, lateral | hacia delante |
| **22** | cadera izquierda, adelante/atrás | hacia el centro del pato |
| **23** | rodilla izquierda | hacia el centro del pato |
| **24** | tobillo izquierdo | hacia fuera |
| **30** | cuello, adelante/atrás | hacia la izquierda |
| **31** | cabeza, asentir | hacia la izquierda |
| **32** | cabeza, giro | hacia abajo |
| **33** | cabeza, inclinación lateral | hacia delante |
| **34** | pico | hacia la izquierda |


## Cableado

![HUB → 10–14, 20–24, 30–34 → HAT](img/wiring.webp)

- Del HUB salen cuatro ramas: **10 → 11 → 12 → 13 → 14**, **20 → 21 → 22 → 23 → 24**, **30 → 31 → 32 → 33 → 34 → HAT** y el sensor de equilibrio **IMU (número 200)**. Da igual qué rama va en qué conector del HUB.
- Los dos conectores de un servo son iguales: cualquiera puede ser la «entrada».
- Pines del HD-1910: **1 señal, 2 V, 3 masa**. En el XL330 el orden es el inverso, así que no uses nunca un cable o adaptador de XL330 sin medirlo.
- **Servo 34 → HAT necesita un cable cruzado** (conector de 2.0 mm a conector de 2.5 mm, con los pines 1 y 3 intercambiados). Mídelo antes de dar corriente por primera vez.
- La corriente de las patas va del HUB directamente a las patas, nunca a través del HAT (3 A como máximo).
- Pon un fusible de 5 A y un interruptor entre la batería y el HUB.
- Conecta y desconecta solo con la alimentación **apagada**. Un HD-1910 nunca debe recibir más de **8.4 V**; una batería llena está justo en ese límite. En la mesa usa 7.4 V con límite de corriente.

## Antes de empezar

- Los 15 servos tienen su número, están etiquetados y están en 2048. Los platos no se han movido desde entonces.
- La alimentación está apagada y la batería fuera hasta el último paso.
- Discos traseros: los servos **30 y 31 necesitan el disco pasivo detrás**, porque ahí entran tornillos. kryakva lo quita de los demás servos. En nuestras piezas, **UNVERIFIED**.
- Mide cada cable de servo: solo 1–1, 2–2 y 3–3 conectados, ningún otro par. Todos los hilos son negros y algunos cables se venden como «reverse» (invertidos).

**Contado a partir de los pasos.** Tornillos: 11 × M2.5×6, 6 × M2×4, 102 × M2×5, 9 × M2×6, 4 × ⌀2.3–2.5 ?. Rodamientos: 3 × 10×15×3, 11 × 16×22×4. M2×4 no está en la BOM: cómpralo aparte.

## La longitud del tornillo importa

El plato solo tiene **2.5 mm** de grosor y la carcasa del servo empieza 0.5 mm detrás. Un tornillo demasiado largo presiona la carcasa y **bloquea o daña el servo**. Estas medidas están calculadas con el modelo 3D de Feetech y nuestras piezas impresas; ninguna se ha probado con piezas reales (**UNVERIFIED**).

| Dónde | Pasos | Plástico bajo la cabeza | Entra / espacio | Usa |
|---|---|---|---|---|
| En un plato | R2, R3, R6, T8, T10, H2, H5 | 2.6–3.0 mm | 2.0–2.4 / 2.5 mm | **M2×5** |
| En un plato o disco trasero a través de plástico más grueso | H3, H11 | 3.3–3.4 mm | 1.6–1.7 / 2.5 mm | **M2×5** |
| Pico en su plato | H8 | 3.7–4.2 mm | 1.8–2.3 / 2.5 mm | **M2×6** |
| En la carcasa de un servo | R1, R4, T3, T7, H1, H4 | 1.8–2.0 mm | 3.0–3.2 / 3.5 mm | **M2×5** |
| Placa frontal | T9 | 1.5 mm | 3.5 / 3.5 mm | **M2×5** |
| Placa del torso y parte trasera del soporte de cadera | T1, T9 | 0.8–1.0 mm | 3.0–3.2 / 3.5 mm | **M2×4** |
| Placa del torso + pestaña del soporte de batería | T3 | 3.4 mm | 2.6 / 3.5 mm | **M2×6** |
| Tobillo en el pie | R5 | 1.5 mm | 4.5 / 12 mm | **M2×6** |
| Plástico en plástico | T6 | – | – | **M2×5** |
| Plástico en plástico | T7 | – | – | **M2×6** |
| Plástico en plástico | H7, H9, H12 | 1.6–2.4 mm | – | **M2.5×6** |
| Tapa del muslo, centro trasero del servo | T11 | 1.5 mm | – / 4.1 mm | **⌀2.3–2.5 ?** |


- **Prueba primero un tornillo**, a mano. Si se pone duro antes de que asiente la cabeza, sácalo y usa uno más corto. Después de cada unión con un plato, gira la articulación a mano: debe sentirse igual que antes.
- Donde el plástico más grueso deja a M2×5 solo 1.6 mm de agarre, M2×6 entraría 2.6–2.7 mm. Eso sobrepasa el plato, pero se queda justo antes de la carcasa. Úsalo solo si M2×5 no sujeta, y solo después de probarlo a mano.
- La BOM solo incluye tornillos autorroscantes. Los agujeros del plato miden 1.6 mm, lo habitual para una rosca **métrica** M2. Mira primero dentro de un agujero: si ves rosca, usa ahí tornillos métricos.

<a id="S"></a>

# Preparar los servos

Haz esto una vez con cada uno de los 15 servos, antes de montar nada. Necesitas la placa FE-URT-2, un ordenador con Windows y el programa [FD](https://www.feetechrc.com/software.html) de Feetech (usamos la versión 1.9.8.3). Los números azules de las imágenes corresponden a las líneas numeradas. Hicimos estos pasos con nuestros propios servos.

<a id="S1"></a>

## S1. Conecta un servo

![S1](img/S1.webp)

1. Conecta **un solo** servo a un conector blanco `TTL-Bus` de 3 pines de la URT-2. Los conectores son distintos (2.0 mm y 2.5 mm), así que necesitas un cable adaptador. En el servo, el conector está en la muesca del lado de la etiqueta.
2. Mide antes el cable: pin 1 del servo a `S`, pin 2 a `V1`, pin 3 a `G`. En nuestro cable, el blanco es `S`, el rojo `V1` y el negro `G`. Los colores pueden variar: fíate del multímetro.
3. Conecta la URT-2 al ordenador con un cable USB **de datos**. El servo se alimenta por USB.

✓ **Comprueba:** En el Administrador de dispositivos de Windows aparece una línea con **CH343** en **Ports (COM & LPT)** (Puertos). Recuerda su número COM.

⚠ **Atención:** El interruptor `3V3` / `5V` solo ajusta el nivel de la señal; a nosotros nos funciona en `3V3`.

<a id="S2"></a>

## S2. Aliméntalo con la batería

![S2](img/S2.webp)

1. Para cualquier movimiento con carga, añade una batería o una fuente de alimentación y **deja el USB conectado**. Conecta **+** a `V1` y **−** a `G`, el par del lado `TTL-Bus`. El par `V2` / `G` queda vacío.
2. Usa 7.4 V y nunca más de **8.4 V**. La placa admite hasta 12 V, pero el servo no. Mide antes la batería y pon un fusible de 2 A en el cable **+**.
3. Para encender: primero el USB, después la batería. Para apagar: primero la batería, después el USB.
4. Para encontrar un servo y darle su número basta el USB: la placa le pasa unos 5 V. Nuestros servos también se movieron así hasta el centro, sin nada fijado a ellos. En ese caso, los bornes azules quedan vacíos.

✓ **Comprueba:** Entre `V1` y `G`, el multímetro marca unos 5 V solo con USB, o la tensión de la batería si está conectada.

⚠ **Atención:** ¿Se pueden conectar los dos a la vez? Sí, es el cableado del propio fabricante: [la hoja de Feetech](https://akizukidenshi.com/goodsaffix/URT-2.pdf) muestra el USB y la alimentación externa conectados juntos, y [la guía de ArmDojo](https://armdojo.com/blogs/guides/feetech-servo-setup-guide-fe-urt-2-wiring-voltage-ids) dice lo mismo para el HD-1910. Algunas guías advierten que la corriente podría volver al ordenador; en nuestra placa no vimos ninguna señal de ello. Guíate por las letras de la placa: en una imagen de la hoja de Feetech, + y − están intercambiados.

<a id="S3"></a>

## S3. Conecta FD con la placa

![S3](img/S3.webp)

1. Abre FD. En **Com**, elige tu número COM.
2. Pon **BaudR** en **1000000**. FD empieza con 115200 y un servo nuevo no responde a esa velocidad.
3. Haz clic en **Open**.

✓ **Comprueba:** El botón ahora dice **Close**.

⚠ **Atención:** ¿No hay ningún número COM en la lista? Prueba primero otro cable USB: algunos solo cargan. Después prueba el controlador `CH341SER` de WCH.

<a id="S4"></a>

## S4. Encuentra el servo

![S4](img/S4.webp)

1. Haz clic en **Search**.
2. Un servo nuevo aparece con el ID **1** y el nombre HDS1910.
3. Haz clic en su línea para seleccionarlo.

✓ **Comprueba:** Encima de la lista aparece **Select ID:1**. A la derecha, **Voltage** marca unos 4.5 V con USB, o la tensión de la batería, y **State** indica **Normal**.

⚠ **Atención:** ¿No encuentra nada? Revisa **BaudR** y el cable. Conecta solo un servo: todos los servos nuevos tienen el número 1 y se estorban entre sí.

<a id="S5"></a>

## S5. Asígnale su número

![S5](img/S5.webp)

1. Abre la pestaña **Programming**.
2. Haz clic en la línea **Main ID**.
3. Escribe el número nuevo abajo a la derecha, por ejemplo **10**. La tabla de números de los servos, más arriba, indica cuál necesitas.
4. Haz clic en el botón **Save** que está al lado, **no** en el de arriba.

⚠ **Atención:** No cambies nada más en esta tabla.

<a id="S6"></a>

## S6. «Parameter save failed» es normal aquí

![S6](img/S6.webp)

1. Puede que FD diga ahora **Parameter save failed** (error al guardar). Haz clic en **OK**. No guardes otra vez.
2. Haz clic en **Search**.
3. El servo aparece con su número nuevo.

✓ **Comprueba:** En la lista solo está el número nuevo.

⚠ **Atención:** El servo responde enseguida con su número nuevo. Es probable que FD siga esperando al antiguo. Si el número antiguo sigue en la lista, repite el paso S5.

<a id="S7"></a>

## S7. Muévelo a 2048

![S7](img/S7.webp)

1. No debe haber nada fijado al servo y su eje debe girar libremente. Abre la pestaña **Debug** y haz clic en la línea del servo.
2. Escribe **Acc 10**, **Speed 200** y **Goal 2048**.
3. Haz clic en **Set**. Si el servo no se mueve, marca **Torque Enable** y haz clic otra vez en **Set**.
4. Espera a que se detenga y lee **Position**.

✓ **Comprueba:** **Position** marca 2048, o un paso más o menos.

⚠ **Atención:** Nunca dejes **Acc** en 0: significa aceleración máxima y el servo da un salto. El botón **Offset** no hace falta.

<a id="S8"></a>

## S8. Etiquétalo y pasa al siguiente

![S8](img/S8.webp)

1. Desconecta primero la batería, si la usas, después el cable USB y por último el servo.
2. Escribe su número en el campo blanco **ID** del servo o pégale una etiqueta.
3. No gires más su eje. Si se ha movido, repite el paso S7.
4. Haz los pasos S1 a S7 con el siguiente servo. Marca cada uno en la imagen.

✓ **Comprueba:** 15 servos con 15 números distintos, todos en 2048.

⚠ **Atención:** ¿El plato aún no está montado? Móntalo ahora, con el servo en 2048 y desconectado. Elige la posición en la que los agujeros queden mejor alineados con los bordes de la carcasa. En nuestras piezas, **UNVERIFIED**.

<a id="R"></a>

# Pata derecha

Sobre la mesa, sin el torso.

<a id="R1"></a>

## R1. Servos 12 y 13 en la placa del muslo

![R1](img/R1.webp)

1. Coloca el servo **12** y el servo **13** uno al lado del otro, con los platos hacia el mismo lado. 12 va tumbado y 13 de pie, con la cola hacia arriba.
2. Pon `upper_leg_rigidity_plate` sobre los dos platos. Cada plato queda en el centro de su anillo.
3. Dos tornillos en cada servo.

✓ **Comprueba:** Los dos platos giran sin tocar la placa.

Fotos reales (kissqy): [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="R2"></a>

## R2. Soporte de cadera en el servo 12

![R2](img/R2.webp)

1. Encaja un rodamiento 16×22×4 en el resalte redondo de `hip_l`.
2. Servo 12 en 2048: pon `hip_l` sobre el plato como en el dibujo. La segunda cara redonda mira hacia el frente del pato.
3. Cuatro tornillos, en cruz. El rodamiento queda dentro del anillo de la placa.

✓ **Comprueba:** El soporte apoya plano en el plato y oscila libremente.

⚠ **Atención:** El archivo se llama `hip_l` para las dos patas: es la misma pieza, no una izquierda.

Fotos reales (kissqy): [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="R3"></a>

## R3. Espinilla en el servo 13

![R3](img/R3.webp)

1. Encaja un rodamiento 16×22×4 en el resalte redondo de `leg`.
2. Servo 13 en 2048: mantén la espinilla **recta hacia abajo**.
3. Los cuatro agujeros forman una X, no un +. El plato tiene 8 agujeros, así que coinciden **sin mover el plato**. Cuatro tornillos.

✓ **Comprueba:** En 2048 la rodilla está recta.

⚠ **Atención:** Si los agujeros no coinciden, para. No gires el plato ni el servo para forzar el encaje.

Fotos reales (kissqy): [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="R4"></a>

## R4. Servo 14 en la espinilla

![R4](img/R4.webp)

1. El servo **14** va en el lado **interior** de la espinilla, con el plato **hacia fuera**, en sentido contrario a la espinilla.
2. Su centro trasero queda alineado con el pivote redondo de la parte baja de la espinilla.
3. Dos tornillos a través de la espinilla hasta el servo.

✓ **Comprueba:** Aún llegas a los dos conectores del servo 14.

Fotos reales (kissqy): [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="R5"></a>

## R5. El pie

![R5](img/R5.webp)

1. Mete a presión el rodamiento pequeño 10×15×3 en la pared **interior** de `ankle_right`, desde dentro.
2. Coloca `ankle_right` en `foot_right`. Un tornillo M2×6 desde arriba.
3. Estira la suela blanda `sole_right` sobre la parte de abajo.

⚠ **Atención:** Nuestro `ankle_right` es una sola pieza en forma de U. La versión de kissqy son dos piezas, por eso las fotos se ven distintas.

Fotos reales (kissqy): [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="R6"></a>

## R6. Pie en el servo 14

![R6](img/R6.webp)

1. Acerca el pie desde abajo. El pivote de la espinilla entra en el rodamiento pequeño; el plato queda detrás de la pared con cuatro agujeros.
2. Servo 14 en 2048: mantén la suela horizontal.
3. Cuatro tornillos desde fuera.

✓ **Comprueba:** El pie se inclina libremente adelante y atrás, y en 2048 la suela está horizontal.

Fotos reales (kissqy): [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="R7"></a>

## R7. Cables 12 → 13 → 14

![R7](img/R7.webp)

1. Un cable del conector **inferior** de 12 al conector **delantero** de 13.
2. Un cable del conector **trasero** de 13 al conector **trasero** de 14.
3. Deja libre el conector **superior** de 12 para el paso T10. El otro conector de 14 queda vacío: es el final de la cadena.

✓ **Comprueba:** Dobla la rodilla y el tobillo hasta el tope en ambos sentidos. Ningún cable se tensa ni queda pellizcado.

Fotos reales (kissqy): [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="L"></a>

# Pata izquierda

La imagen en espejo de la pata derecha: servos 20–24 en lugar de 10–14.

<a id="L1"></a>

## L1. Servos 22 y 23 en la placa del muslo

![L1](img/L1.webp)

1. Coloca el servo **22** y el servo **23** uno al lado del otro, con los platos hacia el mismo lado. 22 va tumbado y 23 de pie, con la cola hacia arriba.
2. Pon `upper_leg_rigidity_plate` sobre los dos platos. Cada plato queda en el centro de su anillo.
3. Dos tornillos en cada servo.

✓ **Comprueba:** Los dos platos giran sin tocar la placa.

Fotos reales (kissqy): [leg-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-01-studio.webp)

<a id="L2"></a>

## L2. Soporte de cadera en el servo 22

![L2](img/L2.webp)

1. Encaja un rodamiento 16×22×4 en el resalte redondo de `hip_l`.
2. Servo 22 en 2048: pon `hip_l` sobre el plato como en el dibujo. La segunda cara redonda mira hacia el frente del pato.
3. Cuatro tornillos, en cruz. El rodamiento queda dentro del anillo de la placa.

✓ **Comprueba:** El soporte apoya plano en el plato y oscila libremente.

⚠ **Atención:** El archivo se llama `hip_l` para las dos patas: es la misma pieza, no una izquierda.

Fotos reales (kissqy): [leg-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-02-studio.webp) · [leg-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-03-studio.webp)

<a id="L3"></a>

## L3. Espinilla en el servo 23

![L3](img/L3.webp)

1. Encaja un rodamiento 16×22×4 en el resalte redondo de `leg`.
2. Servo 23 en 2048: mantén la espinilla **recta hacia abajo**.
3. Los cuatro agujeros forman una X, no un +. El plato tiene 8 agujeros, así que coinciden **sin mover el plato**. Cuatro tornillos.

✓ **Comprueba:** En 2048 la rodilla está recta.

⚠ **Atención:** Si los agujeros no coinciden, para. No gires el plato ni el servo para forzar el encaje.

Fotos reales (kissqy): [leg-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-04-studio.webp) · [leg-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-05-studio.webp)

<a id="L4"></a>

## L4. Servo 24 en la espinilla

![L4](img/L4.webp)

1. El servo **24** va en el lado **interior** de la espinilla, con el plato **hacia fuera**, en sentido contrario a la espinilla.
2. Su centro trasero queda alineado con el pivote redondo de la parte baja de la espinilla.
3. Dos tornillos a través de la espinilla hasta el servo.

✓ **Comprueba:** Aún llegas a los dos conectores del servo 24.

Fotos reales (kissqy): [leg-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-06-studio.webp)

<a id="L5"></a>

## L5. El pie

![L5](img/L5.webp)

1. Mete a presión el rodamiento pequeño 10×15×3 en la pared **interior** de `ankle_left`, desde dentro.
2. Coloca `ankle_left` en `foot_left`. Un tornillo M2×6 desde arriba.
3. Estira la suela blanda `sole_left` sobre la parte de abajo.

⚠ **Atención:** Nuestro `ankle_left` es una sola pieza en forma de U. La versión de kissqy son dos piezas, por eso las fotos se ven distintas.

Fotos reales (kissqy): [leg-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-07-studio.webp) · [leg-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-08-studio.webp) · [leg-09](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-09-studio.webp)

<a id="L6"></a>

## L6. Pie en el servo 24

![L6](img/L6.webp)

1. Acerca el pie desde abajo. El pivote de la espinilla entra en el rodamiento pequeño; el plato queda detrás de la pared con cuatro agujeros.
2. Servo 24 en 2048: mantén la suela horizontal.
3. Cuatro tornillos desde fuera.

✓ **Comprueba:** El pie se inclina libremente adelante y atrás, y en 2048 la suela está horizontal.

Fotos reales (kissqy): [leg-10](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-10-studio.webp) · [leg-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-11-studio.webp) · [leg-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-12-studio.webp)

<a id="L7"></a>

## L7. Cables 22 → 23 → 24

![L7](img/L7.webp)

1. Un cable del conector **inferior** de 22 al conector **delantero** de 23.
2. Un cable del conector **trasero** de 23 al conector **trasero** de 24.
3. Deja libre el conector **superior** de 22 para el paso T10. El otro conector de 24 queda vacío: es el final de la cadena.

✓ **Comprueba:** Dobla la rodilla y el tobillo hasta el tope en ambos sentidos. Ningún cable se tensa ni queda pellizcado.

Fotos reales (kissqy): [leg-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-13-studio.webp)

<a id="T"></a>

# Torso y caderas

Conecta los cables de los servos antes de que las piezas los tapen. Las patas se montan al final de este capítulo.

<a id="T1"></a>

## T1. Servos 10 y 20 en la placa del torso

![T1](img/T1.webp)

1. Pon el servo **10** en la abertura derecha de `trunk_base` y el servo **20** en la izquierda, con los **platos hacia ABAJO** a través de los agujeros. Unos pasadores pequeños fijan los bordes delanteros.
2. Un tornillo M2×4 desde abajo en el agujero trasero **exterior** de cada servo.
3. Deja vacíos los dos agujeros traseros **interiores**: los usa el paso T3.

✓ **Comprueba:** Derecha es la derecha del pato. Los servos quedan encima de la placa y los platos debajo.

Fotos reales (kissqy): [torso-01](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-01-studio.webp)

<a id="T2"></a>

## T2. Cables de las patas por la ranura

![T2](img/T2.webp)

1. Conecta un cable al conector **interior** del servo 10 y otro al conector interior del servo 20.
2. Pasa los dos hacia abajo por la ranura de la placa. Etiquétalos **11** y **21**.

✓ **Comprueba:** Los dos cables cuelgan bajo la placa sin tocar los platos.

Fotos reales (kissqy): [torso-02](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-02-studio.webp) · [torso-03](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-03-studio.webp)

<a id="T3"></a>

## T3. Soporte de la batería

![T3](img/T3.webp)

1. Acerca `power_support` desde atrás. Sus pestañas inferiores van debajo de la placa y las superiores encima de los servos.
2. Dos tornillos M2×6 desde abajo, a través de la placa y la pestaña.
3. Dos tornillos M2×5 desde arriba en los servos.

✓ **Comprueba:** El soporte está recto y los cables de las patas no quedan pellizcados bajo las pestañas.

Fotos reales (kissqy): [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp)

<a id="T4"></a>

## T4. HUB y sus cables

![T4](img/T4.webp)

1. Nuestro kit de HUB solo trae tres conectores montados. Primero suelda un cuarto conector de 3 pines, del mismo tipo, en el hueco libre `CN7`.
2. Apoya el HUB atravesado sobre los servos 10 y 20.
3. Un cable del HUB a cada conector **exterior** de 10 y 20.
4. Un tercer cable sube hacia el cuello. Etiquétalo **30**.
5. Un cuarto cable cuelga delante del soporte, para la IMU. Etiquétalo **200**.

✓ **Comprueba:** Mide el HUB antes de cerrar nada: sin cortocircuito entre V y G, y los cuatro conectores con el mismo orden de pines que los servos.

⚠ **Atención:** El HUB del dibujo es solo orientativo. kissqy atornilla el suyo a un soporte propio; cómo se fija aquí nuestro kit de HUB está **UNVERIFIED**. La cara de las soldaduras no debe tocar metal. Si `CN7` está conectado al bus también está **UNVERIFIED**: mídelo como los demás conectores. Sin soldar, la IMU puede ir al segundo conector de bus del HAT, con un cable cruzado largo por el cuello.

Fotos reales (kissqy): [torso-04](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-04-studio.webp) · [torso-05](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-05-studio.webp)

<a id="T5"></a>

## T5. Sensor de equilibrio (IMU)

![T5](img/T5.webp)

1. Conecta el cable con la etiqueta **200** al conector de la placa IMU2DXL.
2. Fija la placa plana en la cara delantera del soporte de batería, justo debajo de la placa del torso, con el conector hacia **arriba**. No debe moverse nada.
3. Recoge el cable sobrante por el lateral del soporte, lejos del paso de la batería.

✓ **Comprueba:** La placa está firme y recta. Anota hacia dónde apuntan sus flechas: el software lo necesita.

⚠ **Atención:** La placa responde en el bus de servos como número **200** (prueba en banco, 2026-12-29). No es un servo: nunca le pongas un número de servo. El soporte tiene cuatro agujeros pequeños separados 21.2 × 25.7 mm, hechos para la placa de kissqy; si encaja la IMU2DXL está **UNVERIFIED**. Si no, usa cinta de espuma fina de doble cara. Montada de otra forma que la de kissqy, necesita una nueva calibración.

Fotos reales (kissqy): [torso-06](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-06-studio.webp) · [torso-08](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-08-studio.webp)

<a id="T6"></a>

## T6. Placa de contactos de la batería

![T6](img/T6.webp)

1. Mete la placa banana en la ranura de la parte alta del soporte, con los dos pines dorados hacia el hueco de la batería.
2. Sujétala con `banana_pcb_locker` y dos tornillos M2×5.
3. Lleva los hilos rojo y negro al HUB: + a V, − a G. Pon el fusible y el interruptor en este par.

✓ **Comprueba:** Mídelo: + llega a V, − llega a G, y no hay contacto entre los dos.

⚠ **Atención:** Guíate por las marcas impresas y el multímetro, no por los colores. La batería sigue fuera.

Fotos reales (kissqy): [torso-07](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-07-studio.webp) · [torso-11](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-11-studio.webp) · [banana-battery-rear-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-rear-white.jpg)

<a id="T7"></a>

## T7. Carcasas del cuerpo

![T7](img/T7.webp)

1. Cierra primero `left_shell` y después `right_shell`. El cable del cuello sale por arriba.
2. Un M2×5 desde arriba a través de cada carcasa, en la parte trasera de los servos 10 y 20.
3. Un M2×6 por detrás une las dos carcasas.

✓ **Comprueba:** Los dos pines dorados asoman en el hueco sin tocar ninguna carcasa. Ningún cable queda pellizcado. El paso de la batería está libre.

Fotos reales (kissqy): [torso-12](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-12-studio.webp) · [torso-13](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-13-studio.webp)

<a id="T8"></a>

## T8. Soportes de las caderas

![T8](img/T8.webp)

1. Encaja un rodamiento 16×22×4 en el resalte redondo de cada `yaw2roll`.
2. Servos 10 y 20 en 2048: pon los soportes sobre los platos, con el lado abierto hacia **delante**. Pasa los cables 11 y 21 junto a los soportes.
3. Cuatro tornillos en cada uno, desde abajo.

✓ **Comprueba:** Los dos soportes giran libremente.

⚠ **Atención:** Hazlo antes de los servos 11 y 21: tapan estos tornillos.

Fotos reales (kissqy): [torso-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-14-studio.webp) · [torso-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-15-studio.webp)

<a id="T9"></a>

## T9. Servos 11 y 21

![T9](img/T9.webp)

1. Desliza el servo **11** en el soporte derecho y el **21** en el izquierdo, con los **platos hacia delante** y las colas hacia abajo.
2. Dos tornillos M2×4 en cada uno desde **atrás**.
3. Placa frontal `bearing_roll`: dos M2×5 arriba en el soporte y dos abajo en el servo. Después encaja el rodamiento 16×22×4 en su anillo.
4. Conecta los cables que esperaban a los conectores **exteriores** de 11 y 21.

✓ **Comprueba:** Las dos caderas oscilan de lado sin tirar del cable.

Fotos reales (kissqy): [torso-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-16-studio.webp) · [torso-17](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-17-studio.webp) · [torso-18](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-18-studio.webp) · [torso-19](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/torso-19-studio.webp)

<a id="T10"></a>

## T10. Colocar las patas

![T10](img/T10.webp)

1. Servos 11, 12, 21 y 22 en 2048: mantén cada pata recta hacia abajo.
2. Pon `hip_l` sobre el plato de 11 (pata derecha) o 21 (pata izquierda). Cuatro tornillos en cada una desde **delante**.
3. Un cable del conector **interior** de 11, por encima de la pata, al conector **superior** de 12. Lo mismo de 21 a 22.

✓ **Comprueba:** Mueve cada pata hacia fuera, dentro, delante y atrás. El cable nunca se tensa.

Fotos reales (kissqy): [leg-14](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-14-studio.webp) · [leg-15](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-15-studio.webp)

<a id="T11"></a>

## T11. Tapas de los muslos

![T11](img/T11.webp)

1. Revisa primero todos los cables de las patas: las tapas cierran los conectores de 12 y 22.
2. Coloca `right_upper_leg` y `left_upper_leg` desde fuera.
3. Un tornillo en el centro trasero de cada servo 12, 13, 22 y 23.

✓ **Comprueba:** Dobla una vez más las caderas y las rodillas hasta el tope.

⚠ **Atención:** Esta medida de tornillo está **UNVERIFIED**. El agujero solo tiene unos 4.1 mm de fondo y M2.5×6 parece 0.4 mm demasiado largo. kryakva usa M2.3×4 en su propia tapa. No lo fuerces.

Fotos reales (kissqy): [leg-16](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/leg-16-studio.webp)

<a id="H"></a>

# Cuello y cabeza

El cuello y la cabeza se montan sobre la mesa y van al torso como una sola pieza.

<a id="H1"></a>

## H1. Cuello: servos 30 y 31

![H1](img/H1.webp)

1. Servo **30** abajo con la cola hacia arriba, servo **31** encima con la cola hacia abajo, los dos platos hacia la **izquierda**.
2. Una placa `neck` a cada lado, con cuatro tornillos M2×5 cada una.
3. Un cable corto entre 30 y 31.

✓ **Comprueba:** Los dos servos conservan su disco trasero. Los dos platos y los dos discos giran libremente.

<a id="H2"></a>

## H2. Horquilla del cuello en el servo 32

![H2](img/H2.webp)

1. Servo **32**: plato hacia **abajo**, cola hacia la derecha del pato.
2. Pon desde abajo el rodamiento 16×22×4 y `neck_pitch`. Servo 32 en 2048: la horquilla se abre hacia abajo, con un brazo a la izquierda y otro a la derecha.
3. Cuatro tornillos desde abajo, entre los brazos.

✓ **Comprueba:** La horquilla gira libremente.

⚠ **Atención:** En el robot original, una placa adicional en el servo 32 sujeta este rodamiento (`yaw_bearing_surface`). Nuestro juego impreso no la incluye, así que lo que sujeta el rodamiento está **UNVERIFIED**. Haz este paso antes de meter el cuello: tapa los tornillos.

<a id="H3"></a>

## H3. Soporte de la cabeza en el servo 33

![H3](img/H3.webp)

1. Servo **33**: plato hacia **delante**, cola hacia la derecha del pato.
2. Pasa el primer rodamiento 16×22×4 por el lado del plato y luego pon `yaw_roll_motion` sobre el plato. Servo 33 en 2048: el soporte está horizontal.
3. Cuatro tornillos desde delante. Después encaja el segundo rodamiento en el eje delantero.

✓ **Comprueba:** El soporte gira libremente en los dos rodamientos.

⚠ **Atención:** Hazlo antes de meter el servo 32: tapa estos tornillos.

<a id="H4"></a>

## H4. Servo 32 en el soporte de la cabeza

![H4](img/H4.webp)

1. Empuja el servo **32** con su horquilla hacia arriba dentro de `yaw_roll_motion`.
2. Cuatro tornillos desde arriba.
3. Un cable entre 32 y 33.

✓ **Comprueba:** Gira 32 y 33 a mano. El cable deja holgura suficiente para los dos.

<a id="H5"></a>

## H5. Cuello en la horquilla

![H5](img/H5.webp)

1. Empuja la parte alta del cuello entre los brazos de `neck_pitch`. Servo 31 en 2048: el cuello queda en línea con la horquilla.
2. Cuatro tornillos desde la izquierda en el plato de 31 y cuatro desde la derecha en su disco trasero.
3. Un cable entre 31 y 32.

✓ **Comprueba:** Haz asentir y girar el soporte de la cabeza. El cable no debe engancharse en la horquilla.

<a id="H6"></a>

## H6. En la carcasa inferior de la cabeza

![H6](img/H6.webp)

1. Mete a presión el rodamiento 10×15×3 en la pared lateral **derecha** (del pato) de `bottom_head_shell`.
2. Baja el cuello por la abertura. Los rodamientos de inclinación delantero y trasero caen en sus asientos semicirculares.
3. Pon el servo **34** en su alojamiento a la izquierda, con el plato hacia la **izquierda**.
4. Un cable entre 33 y 34.

✓ **Comprueba:** Los dos rodamientos de inclinación están bien asentados. La cabeza se inclina de lado libremente.

Fotos reales (kissqy): [head-lower-shell](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/head-lower-shell-studio.webp) · [beak-bearing](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-bearing-studio.webp)

<a id="H7"></a>

## H7. Sujeción de los servos

![H7](img/H7.webp)

1. Apoya `motor_support` sobre los servos 33 y 34 y los rodamientos.
2. Cuatro tornillos M2.5×6 desde arriba.

✓ **Comprueba:** El servo 34 no se mueve y la cabeza sigue inclinándose libremente. Si se atasca, afloja los tornillos y vuelve a asentar los rodamientos.

<a id="H8"></a>

## H8. Pico

![H8](img/H8.webp)

1. Pega la pieza blanda `jaw_soft` a `jaw` con cinta de doble cara.
2. Acerca el pico desde abajo. Su pasador entra en el rodamiento pequeño de la derecha y sus cuatro agujeros van sobre el plato de 34, a la izquierda.
3. Servo 34 en 2048: el pico está cerrado. Cuatro tornillos M2×6 desde la izquierda.

✓ **Comprueba:** El pico se abre y se cierra sin rozar.

Fotos reales (kissqy): [beak-installed](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/beak-installed-studio.webp)

<a id="H9"></a>

## H9. Cara: ojo, sensores, ordenador

![H9](img/H9.webp)

1. Pega la pieza del ojo `noenoeil` en `face_part`.
2. Primero el sensor de distancia ToF, después la cámara.
3. Conecta el cable plano de la cámara al ZERO 3W. Después atornilla el ZERO con cuatro M2.5×6.
4. Encaja el HAT en los pines del ZERO. Conecta los cuatro hilos del ToF al HAT.

✓ **Comprueba:** El cable plano está recto y bloqueado, y nada metálico toca la parte trasera del ZERO.

⚠ **Atención:** Compara el orden del conector con las marcas de tu HAT y tu sensor. Los cables genéricos de cuatro hilos no tienen colores fijos.

Fotos reales (kissqy): [01-tof-mount](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/01-tof-mount.jpg) · [02-camera-ribbon](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/02-camera-ribbon.jpg) · [03-zero-clearance](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/03-zero-clearance.jpg)

<a id="H10"></a>

## H10. Cara y altavoz en la cabeza

![H10](img/H10.webp)

1. Coloca la cara terminada en la parte delantera de la carcasa inferior. No la atornilles: la sujetan las dos carcasas de la cabeza.
2. Fija el altavoz plano detrás de la sujeción de los servos, encima del servo 33, y conéctalo al HAT.
3. **Cable cruzado** del conector libre de 34 al HAT.

✓ **Comprueba:** Mide otra vez el cable cruzado: la tensión de la batería solo puede aparecer en el pin central.

⚠ **Atención:** El hilo negro del altavoz **no** es masa. No lo unas nunca a G.

Fotos reales (kissqy): [04-hat-wiring](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/04-hat-wiring.jpg) · [05-head-overview](https://kissqy.github.io/Microduck-kissqy/assets/head-assembly/05-head-overview.jpg)

<a id="H11"></a>

## H11. Cabeza en el torso

![H11](img/H11.webp)

1. Baja el cuello entre las dos orejas de las carcasas del cuerpo. Servo 30 en 2048: el cuello queda como en el dibujo.
2. Cuatro tornillos desde la izquierda en el plato de 30 y cuatro desde la derecha en su disco trasero.
3. Conecta el cable del HUB que esperaba al conector libre de 30.

✓ **Comprueba:** Mueve el cuello y la cabeza por todo su recorrido. El cable no se tensa. Deja un bucle suelto en cada articulación.

Fotos reales (kissqy): [05-head-neck](https://kissqy.github.io/Microduck-kissqy/assets/body-assembly/05-head-neck.jpg)

<a id="H12"></a>

## H12. Cerrar la cabeza

![H12](img/H12.webp)

1. Pega `soft_mouth_top` bajo el borde delantero con cinta de doble cara.
2. Coloca `top_head_shell`. Sujeta la cara.
3. Tres tornillos M2.5×6 desde abajo.

✓ **Comprueba:** Ningún cable queda pellizcado. El pico, asentir, girar e inclinar siguen moviéndose libremente.

<a id="H13"></a>

## H13. Batería y primer encendido

![H13](img/H13.webp)

1. Pon el pato en un **soporte**, con los pies en el aire. Interruptor apagado.
2. Mide la batería: nunca más de **8.4 V**.
3. Desliza la NP-F550 desde abajo hacia arriba hasta que los dos pines dorados entren en sus contactos.
4. Enciende y **prueba primero la parada de emergencia**. Solo después calibra y mueve.

✓ **Comprueba:** Nada se calienta y Studio muestra los 15 servos.

⚠ **Atención:** Olor, calor o un servo atascado: apaga de inmediato y saca la batería.

Fotos reales (kissqy): [banana-battery-front-white](https://kissqy.github.io/Microduck-kissqy/assets/boards/banana-battery-front-white.jpg)

# Otras guías ya hechas

| Guía | Qué es | Ten en cuenta la diferencia |
|---|---|---|
| [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy) | Las mejores fotos de un montaje HD-1910 real | Piezas impresas propias, algunas distintas de las nuestras |
| [axsystemshq/kryakva](https://github.com/axsystemshq/kryakva) | Guía 3D interactiva para HD-1910, en inglés y ruso | Piezas rediseñadas: sus longitudes de tornillo no son las nuestras |
| [lsk0522/microduck](https://github.com/lsk0522/microduck) | PDF de 35 páginas en coreano con tabla de tornillos | Para las piezas originales con XL330 |
| [fanhao375/microduck-replica-cad](https://github.com/fanhao375/microduck-replica-cad) | Origen de nuestras piezas impresas, con un manual de 21 páginas | Muestra vistas de piezas, no pasos |


# Créditos y licencia

**CC BY-NC-SA 4.0**: puedes compartir y adaptar citando la autoría y con la misma licencia, **sin uso comercial**. La lista completa de fuentes está en [LICENSE.md](LICENSE.md). No oficial: sin relación con Pollen Robotics ni Feetech.
