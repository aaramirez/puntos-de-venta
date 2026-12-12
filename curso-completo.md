# Puntos de venta

> El punto de venta de punta a punta, contado para cualquier área: la adquirencia y la afiliación del comercio, el terminal y su aplicación, PCI PTS, la banda y el chip, el diálogo EMV, el pago sin contacto, las billeteras móviles y SoftPOS, la gestión de terminales a distancia y la conectividad hasta el adquirente.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/puntos-de-venta/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/puntos-de-venta/temario.html.

## Parte 1 · El comercio y su adquirente

Quién pone el terminal en el mostrador, cómo afilia al comercio, cuánto le cobra y cómo le paga.

### 01. El mapa: del mostrador al adquirente

Los actores de una compra presencial, en una página, y el lugar del terminal entre el comercio, el adquirente, el procesador y la red.

- La analogía del cobrador que trabaja para la tienda: el adquirente
- Las tarjetas en una sección (el modelo de cuatro partes a fondo está en Cómo funciona un banco, cap. 12)
- Los actores del lado del comercio: adquirente, procesador adquirente, proveedor de terminales y técnico de campo
- Tipos de punto de venta: de mostrador, inalámbrico, integrado a la caja, móvil y desatendido
- Lo que viaja y lo que se queda: qué datos salen del terminal y cuáles nunca
- La panadería del curso y su primer sábado con tarjetas

**Laboratorios**

- Sigue la compra: un cliente paga el pan; mira qué hace el terminal, qué envía al adquirente, qué vuelve y qué queda para el cierre del lote
- ¿Qué terminal le sirve?: elige comercio (panadería, taxi, gasolinera, tienda con caja registradora) y mira qué tipo de punto de venta conviene y por qué

**Lo que te llevas:** El terminal es la punta visible de una cadena del adquirente: el comercio ve el aparato, pero el servicio es la afiliación, la red y el depósito.

### 02. Adquirencia: afiliar al comercio, cobrarle y pagarle

Cómo un adquirente evalúa y da de alta a un comercio, cómo arma la tasa que le cobra y cómo le deposita lo que vendió.

- Qué hace un adquirente y por qué asume el riesgo del comercio
- La afiliación: conocer al comercio, su actividad, el código de categoría (MCC) y la evaluación de riesgo
- La tasa de descuento por dentro: intercambio, tarifa de la red y margen del adquirente
- El abono al comercio: plazos, comisiones, retenciones y el resumen de liquidación
- El riesgo del comercio: el que cierra y deja contracargos, el que procesa ventas ajenas y el que lava (la prevención de lavado está en Prevención de lavado y sanciones)
- Agregadores y facilitadores para los comercios más pequeños, en una línea (a fondo en Pasarelas de pago)
- La compensación entre bancos en una línea (a fondo en Procesadores de tarjetas)

**Laboratorios**

- Afilia a la panadería: completa la solicitud, elige el MCC y mira cómo cambian el nivel de riesgo, la tasa y el plazo de abono; repite con una agencia de viajes
- ¿Cuánto recibe el comercio?: mueve el monto, el tipo de tarjeta, el intercambio y el margen, y mira el reparto de cada compra entre comercio, adquirente, red y emisor

**Lo que te llevas:** El adquirente vende tres cosas juntas: aceptar tarjetas, asumir el riesgo del comercio y pagarle a tiempo; la tasa de descuento paga las tres.

## Parte 2 · El terminal

La computadora blindada del mostrador: su *hardware*, su aplicación de pago y el estándar que dice cuándo se puede confiar en ella.

### 03. El terminal por dentro: una computadora blindada

El procesador seguro, los lectores, el teclado de PIN, los sensores que lo borran si lo abren, la batería y el sistema operativo.

- La analogía de la caja fuerte con teclado: lo que se ve y lo que protege
- El procesador seguro y la memoria donde viven las claves
- Tres lectores: banda magnética, chip de contacto y antena sin contacto
- El teclado de PIN y la pantalla: por qué el PIN se cifra en el teclado
- Los sensores de apertura: el terminal que se borra si alguien lo abre
- Impresora, batería, comunicaciones y sistema operativo (propietario o Android)
- Integrado a la caja, semiintegrado o independiente: cómo se conecta con la caja registradora

**Laboratorios**

- Abre el terminal: desarma un terminal simulado capa por capa, mira qué protege cada componente y qué pasa con las claves cuando cortas el sensor de apertura
- Caja integrada: conecta la caja registradora de la panadería al terminal de tres formas y mira quién ve el número de la tarjeta en cada una

**Lo que te llevas:** El terminal es seguro porque se defiende solo: si lo abren, borra sus claves y deja de servir.

### 04. La aplicación de pago: menús, transacciones y cierre de lote

El programa que corre en el terminal: las transacciones que sabe hacer, los *kernels* certificados, el lote del día y las apps de valor agregado.

- Qué hace la aplicación de pago: venta, anulación, devolución, propina, cuotas y consulta
- Los *kernels* EMV: piezas certificadas que la aplicación no puede tocar
- El lote: acumular las ventas del día y cerrarlo
- Ventas fuera de línea: cuándo se permiten y qué riesgo traen
- Terminales Android y apps de valor agregado: fidelización, inventario y recargas
- La certificación de la aplicación con el adquirente y las redes

**Laboratorios**

- Un sábado en la caja: haz ventas, una anulación, una devolución y una propina, cierra el lote y mira qué resumen se envía al adquirente
- Sin conexión: corta la red a media mañana, sigue vendiendo con el límite fuera de línea y mira qué pasa cuando vuelve y una de esas ventas se rechaza

**Lo que te llevas:** La aplicación de pago orquesta, pero no decide sola: los *kernels* certificados hablan con la tarjeta y el adquirente decide en línea.

### 05. PCI PTS: el aparato en el que se puede confiar

Qué evalúa el estándar de los dispositivos que reciben el PIN, cómo se aprueba un modelo, cuándo vence y qué hacer con los terminales manipulados.

- Por qué el aparato necesita su propio estándar: el PIN pasa por él
- Lo que evalúa PCI PTS POI: seguridad física, lógica, del PIN y de los datos de la tarjeta (SRED)
- La lista pública de dispositivos aprobados y la fecha de vencimiento de cada modelo
- Terminales manipulados: el aparato cambiado de noche y el lector agregado
- La carga de claves y DUKPT, en una línea (a fondo en Cómo funciona un banco, cap. 21)
- Cifrado punto a punto (P2PE) y su efecto en el alcance de PCI DSS, en una línea (a fondo en el cap. 22)

**Laboratorios**

- ¿Está aprobado?: busca cinco modelos ficticios en una lista de dispositivos aprobados, lee su fecha de vencimiento y decide cuáles hay que reemplazar este año
- Inspección del mostrador: compara un terminal sano y uno manipulado en fotos simuladas, y encuentra las cuatro diferencias que debe ver el cajero de la panadería

**Prácticas**

- Busca en la web del PCI SSC la lista pública de dispositivos PTS aprobados y filtra por un fabricante conocido. Qué observar: qué versión del estándar cumple cada modelo y cuándo vence su aprobación

**Lo que te llevas:** Un terminal es tan confiable como su aprobación vigente y su revisión diaria: el estándar certifica el modelo, el comercio cuida el aparato.

## Parte 3 · Leer la tarjeta

Del rayón magnético al teléfono: por qué el chip cambió todo, cómo conversan la tarjeta y el terminal, y cómo se paga sin tocar nada.

### 06. De la banda al chip: por qué el mundo migró a EMV

La banda se copia en segundos y el chip no: qué guarda cada uno, qué es EMV y quién paga el fraude cuando alguien no migró.

- La analogía de la foto y la firma en vivo: la banda repite siempre lo mismo, el chip firma cada compra
- Qué guarda la banda: las pistas 1 y 2 y por qué se clonan
- El chip como computadora: aplicaciones, claves y contadores
- EMVCo y las especificaciones: quién las escribe y qué cubren
- El cambio de responsabilidad: si uno de los dos no tiene chip, paga el fraude el que se quedó atrás
- El respaldo por banda (*fallback*) y por qué se vigila

**Laboratorios**

- Clonar la banda: copia una banda y un chip simulados y reutiliza los datos en otro terminal; mira por qué la copia del chip no pasa
- ¿Quién paga el fraude?: combina tarjeta con o sin chip y terminal con o sin chip, y mira a quién le toca la pérdida en cada caso

**Lo que te llevas:** La banda presenta un dato fijo y el chip una firma que no se repite: por eso el fraude se mudó a donde no hay chip.

### 07. El diálogo EMV paso a paso

La conversación entre la tarjeta y el terminal: elegir la aplicación, leer datos, autenticar, verificar al cliente, evaluar el riesgo y decidir en línea o fuera de línea.

- Selección de la aplicación: el AID y la lista de aplicaciones de la tarjeta
- Lectura de registros y autenticación fuera de línea: SDA, DDA y CDA en palabras simples
- Restricciones de procesamiento: fechas, país y servicios permitidos
- Verificación del tarjetahabiente (CVM): PIN en línea, PIN fuera de línea, firma o nada
- Gestión de riesgo del terminal: límite de piso y selección aleatoria
- El análisis de acción: las reglas del emisor y del terminal (IAC y TAC) votan
- El criptograma: aprobar fuera de línea, ir en línea o rechazar (la matemática del ARQC está en Cómo funciona un banco, cap. 21)
- La respuesta del emisor y los *scripts* que cambian la tarjeta

**Laboratorios**

- El diálogo en cámara lenta: inserta la tarjeta y avanza paso a paso; mira cada comando, la respuesta de la tarjeta y las etiquetas TLV que se van llenando
- Quién vota qué: cambia la lista CVM, el límite de piso y los códigos de acción, y mira si la compra termina aprobada fuera de línea, en línea o rechazada
- El *script* del emisor: el emisor bloquea la tarjeta en la respuesta; mira cómo el terminal se lo entrega al chip y qué pasa en la siguiente compra

**Prácticas**

- Con un decodificador TLV de EMV de código abierto, decodifica los datos de chip de una transacción de ejemplo publicada en una guía pública. Qué observar: el monto, la moneda, el contador de transacciones, el resultado de la verificación y el criptograma

**Lo que te llevas:** En EMV la tarjeta, el terminal y el emisor votan por turnos con reglas escritas: entender el diálogo es saber quién decidió cada compra.

### 08. Sin contacto: acercar y listo

La antena, el medio segundo que dura el pago, los límites sin PIN y los *kernels* de cada red.

- NFC en palabras simples: una conversación a cuatro centímetros
- El reto del medio segundo: un diálogo EMV recortado para que la tarjeta no se mueva
- Los *kernels* sin contacto de cada red y el terminal que los tiene todos
- Límites sin PIN: por compra y acumulados, y quién los define
- Transporte y tránsito: pagar el bus con la tarjeta de siempre
- Los ataques de relevo y por qué la distancia y el tiempo son la defensa

**Laboratorios**

- Acerca la tarjeta: mueve la distancia y el tiempo de contacto y mira en qué paso se corta el pago y qué ve el cliente
- Límites sin PIN: mueve el límite por compra y el acumulado, y mira cuántas compras de un día pasan sin PIN y cuánto podría gastar un ladrón con una tarjeta robada

**Lo que te llevas:** El pago sin contacto cambia un poco de seguridad por mucha velocidad, y los límites sin PIN fijan cuánto se cambia.

### 09. Billeteras móviles y SoftPOS: el teléfono a los dos lados del mostrador

El teléfono del cliente que paga como una tarjeta y el teléfono del comercio que cobra como un terminal.

- Las billeteras del teléfono como ejemplos públicos del mercado: qué guardan y qué no
- Elemento seguro o emulación por *software* (HCE): dónde vive la tarjeta en el teléfono
- El token del dispositivo, en una línea (la tokenización y su ciclo de vida a fondo están en Pasarelas de pago)
- La verificación en el propio teléfono (CDCVM): la huella reemplaza al PIN
- SoftPOS y *Tap to Phone*: el teléfono del comercio como terminal
- El estándar PCI MPoC: cómo se protege un terminal que no tiene caja blindada
- El QR en el mostrador, en una línea (los pagos inmediatos con QR están en Switch transaccional y pagos inmediatos)

**Laboratorios**

- Paga con el teléfono: sigue un pago con la billetera del cliente y compara, campo por campo, lo que recibe el terminal frente a una tarjeta física
- La panadería sin terminal: cobra con un teléfono SoftPOS y mira qué protege el *hardware* en el terminal clásico y qué protege el *software* en el teléfono

**Lo que te llevas:** En el teléfono la tarjeta se vuelve un token y el terminal una aplicación: cambia el aparato, se mantiene el diálogo EMV.

## Parte 4 · Operar el parque de terminales

Miles de terminales en la calle que hay que instalar, configurar, actualizar, conectar y atender sin visitar uno por uno.

### 10. Gestión de terminales: el parque a distancia

El sistema de gestión de terminales (TMS): inventario, parámetros, descarga de aplicaciones, claves y el ciclo de vida del aparato.

- La analogía del administrador de celulares de una empresa: todos se configuran desde el centro
- El inventario: cada terminal con su número de serie, su comercio, su versión y su estado
- Parámetros por comercio y por grupo: monedas, cuotas, propina, límites y menús
- Descargas de aplicaciones y del sistema operativo: por grupos, por horario y con vuelta atrás
- Carga remota de claves, en una línea (a fondo en Cómo funciona un banco, cap. 21)
- El ciclo de vida: compra, preparación, instalación, cambio, reparación y retiro
- La mesa de ayuda a comercios: lo que se resuelve a distancia y lo que exige una visita

**Laboratorios**

- Consola de gestión: cambia un parámetro para un grupo de mil terminales, lanza la descarga por tandas y mira qué pasa con los que estaban apagados o sin conexión
- Una actualización que salió mal: publica una versión con un error, mira cuántos comercios dejan de vender por hora y decide cuándo volver atrás

**Lo que te llevas:** Un parque de terminales se gobierna desde el centro y por grupos: cada visita al comercio que se evita es costo y tiempo de venta que se gana.

### 11. Conectividad: del terminal al adquirente

Por qué camino viaja la compra: línea telefónica, Ethernet, wifi o datos móviles, y la red privada del adquirente hasta su sistema central.

- De la línea telefónica a IP: la historia en una sección
- Ethernet, wifi y datos móviles: ventajas y fallas de cada una en un comercio real
- SIM para máquinas, APN privado y redes privadas del adquirente
- El mensaje del terminal al adquirente: formatos propios o dialectos de ISO 8583 (el mensaje a fondo está en Procesadores de tarjetas)
- Cifrado del canal con TLS y concentradores de comunicaciones
- Respaldo: la segunda SIM, el segundo operador y el terminal que cambia solo de camino
- Diagnóstico de la conexión: las fallas más comunes y cómo reconocerlas desde la mesa de ayuda

**Laboratorios**

- El camino de la compra: elige cómo se conecta la panadería y mira cada salto hasta el adquirente, con su tiempo y su punto de falla
- Se cae la conexión: corta wifi, datos o el enlace del adquirente, y mira cuánto tarda el terminal en cambiar de camino y cuántas ventas se pierden

**Lo que te llevas:** Un terminal sin conexión es un terminal que no vende: la red del punto de venta se diseña con un camino de respaldo.

### 12. Un día en la panadería: de la primera venta al depósito

El curso completo en un día: ventas de todo tipo, un rechazo, una caída, el cierre del lote, el depósito y la decisión de crecer.

- La mañana: chip, sin contacto y teléfono, y lo que el comercio ve en cada caso
- Los rechazos que confunden: los códigos de respuesta traducidos al lenguaje del mostrador
- Anulación, devolución y la venta que el cliente reclama semanas después (los contracargos están en Procesadores de tarjetas)
- El cierre del lote y el resumen de liquidación
- El depósito: lo que vendió, lo que le descontaron y lo que llegó (la conciliación a fondo está en Pasarelas de pago)
- Crecer: varias cajas, una tienda en línea y un adquirente o varios

**Laboratorios**

- El día completo: juega el día de la panadería con ventas, rechazos, una caída y el cierre, y al final cuadra el lote con el depósito del adquirente
- Traductor de rechazos: elige un código de respuesta y mira qué significa, qué decirle al cliente y si conviene reintentar

**Lo que te llevas:** Para el comercio el punto de venta funciona si vende rápido, rechaza poco y deposita lo correcto: cada pieza del curso sirve a esas tres cosas.
