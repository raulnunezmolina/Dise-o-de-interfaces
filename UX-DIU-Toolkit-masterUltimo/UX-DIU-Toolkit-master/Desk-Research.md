# MARINA360 · Investigación de escritorio

**Tarea 1.1 · Desk Research**  
Raúl Núñez Molina · 2.º DAW · Diseño de Interfaces Web · Curso 2026/27

## 1. Objetivo

MARINA360 es una aplicación web que reúne los servicios de un puerto deportivo. Permite buscar amarres, alquilar embarcaciones, reservar aparcamiento y mesa en restaurantes, y comprar o alquilar material de pesca.

La investigación parte de una situación concreta. Una persona organiza una salida de pesca con amigos, reserva un barco y quiere dejar el coche cerca del embarcadero. Si todavía está esperando la respuesta del propietario, ¿cómo puede saber si le conviene pagar ya el aparcamiento?

Para responder a esta pregunta se estudian tres aspectos de la experiencia de reserva.

- ¿Qué información necesita el visitante para comparar servicios desde el móvil?
- ¿Cómo distingue una solicitud pendiente de una reserva confirmada?
- ¿Qué opciones tiene si cambia el plan o el establecimiento no puede atenderle?

## 2. Método y alcance

Se revisaron las páginas públicas de cuatro plataformas y se seleccionaron cuatro opiniones de Trustpilot relacionadas con disponibilidad y cancelaciones. La selección cubre una plataforma de amarres y tres competidores especializados en servicios que también ofrece MARINA360. La tienda de pesca se analiza desde el diseño del proceso de compra, sin una comparativa comercial específica.

Se diferencian las funciones que describe cada plataforma, las experiencias que cuentan sus usuarios y las propuestas para el proyecto. No se realizaron pagos ni reservas de prueba. La muestra permite detectar posibles problemas, pero no estimar con qué frecuencia ocurren.

## 3. Patrones de diseño

Según la [ley de Jakob](https://lawsofux.com/laws/page/2/), las personas trasladan a una web nueva las expectativas que han adquirido al utilizar otras. En MARINA360 conviene mantener una forma de buscar y reservar que resulte familiar, aunque cada servicio necesite datos distintos.

| Patrón | Referencia | Aplicación en MARINA360 |
|---|---|---|
| Buscador con fechas | Click&Boat permite indicar fechas para buscar barcos. | Al entrar en «Alquiler de embarcaciones», mostrar fecha, número de personas y opción con o sin patrón. |
| Disponibilidad por franja | TheFork vincula las ofertas a las condiciones de la reserva. | Mostrar las horas disponibles para el grupo y señalar en cuáles se aplica una promoción. |
| Estado visible | Navily diferencia el envío de la solicitud y la respuesta del puerto. | Mostrar «Pendiente de confirmación» o «Confirmada» en cada ficha de «Mis reservas», con texto e icono. |
| Instrucciones después de reservar | Parclick explica por separado cómo entrar y salir. | Dejar la matrícula, la ubicación del acceso y el justificante a un toque desde la reserva. |
| Carrito de compra | Convención del comercio electrónico. | Situar el carrito arriba a la derecha con el número de artículos. Para alquilar material, pedir también las fechas de devolución. |
| Resumen antes del pago | Necesidad detectada en las opiniones sobre cancelaciones. | Separar importe del servicio, gastos y total. Indicar cuánto se recuperaría al cancelar en ese momento. |

### Un buscador adaptado a cada servicio

La fecha de una visita puede servir para varias reservas. Otros datos solo tienen sentido dentro de una categoría. Si el usuario cambia de servicio, se conservará la fecha y se le pedirá que revise el horario.

| Servicio | Datos específicos para comprobar disponibilidad |
|---|---|
| Amarre | Llegada, salida, eslora, manga y calado de la embarcación |
| Alquiler de embarcaciones | Duración, personas, patrón y titulación requerida |
| Aparcamiento | Hora de entrada y salida, tipo de vehículo y altura máxima admitida |
| Restaurante | Hora y número de comensales |
| Tienda de pesca | Producto, cantidad y modalidad de compra o alquiler |

## 4. Análisis de la competencia · Benchmarking

Las ventajas se basan en las páginas enlazadas. Las limitaciones recogen riesgos de uso identificados durante el análisis y, cuando se indica, problemas relatados en las reseñas del apartado 5.

### 4.1. [Navily](https://www.navily.com/es/anchor) · Amarres

**Qué hace bien.** Permite planificar la ruta, consultar fondeaderos y enviar una solicitud de amarre. El puerto responde directamente en la aplicación, por lo que el navegante puede consultar allí la confirmación.

**Dónde puede fallar.** Entre el envío y la respuesta hay un periodo de incertidumbre. Si el usuario organiza otros servicios durante esa espera, puede comprometerse con una reserva que luego no podrá aprovechar.

**Qué aplicaríamos.** Tras enviar la solicitud, mostrar «El puerto ha recibido tu solicitud. El amarre aún está pendiente de confirmación». El mismo estado aparecerá en el panel del cliente y en la bandeja del personal del puerto.

### 4.2. [Click&Boat](https://www.clickandboat.com/es/alquiler/tipo-de-alquiler-sin-patron) · Alquiler de embarcaciones

**Qué hace bien.** Ofrece una sección específica para navegar sin patrón y permite acotar la búsqueda por fechas. El visitante puede empezar por la modalidad que necesita.

**Dónde puede fallar.** La expresión «cancelación gratuita» puede generar expectativas distintas sobre la devolución de los gastos de servicio. Una reseña y la respuesta de la empresa ilustran esta diferencia.

**Qué aplicaríamos.** En cada ficha se distinguirá entre contratar patrón y necesitar una titulación. Antes de pagar se mostrará el coste del alquiler y de los extras, con las condiciones de devolución de cada concepto.

### 4.3. [Parclick](https://parclick.es/parking-madrid/mm_jacinto_benavente) · Aparcamiento

**Qué hace bien.** La ficha del aparcamiento de Jacinto Benavente detalla el acceso mediante lectura de matrícula y la salida con el código QR del ticket. El conductor puede anticipar qué hacer en la barrera.

**Dónde puede fallar.** Las instrucciones de acceso resultan insuficientes si el aparcamiento está completo. En las opiniones consultadas aparecen dudas sobre la disponibilidad real y el coste de cancelar en esa situación.

**Qué aplicaríamos.** Comprobar el cupo de reservas al confirmar. En el justificante aparecerá «No puedo entrar», con acceso al teléfono del aparcamiento y a un formulario que incluya automáticamente la referencia.

### 4.4. [TheFork](https://www.thefork.es/restaurante/la-criolla-asador-argentino-r849220/menu) · Restaurantes

**Qué hace bien.** Permite consultar la carta y los precios antes de elegir. Advierte de que las promociones pueden variar según la fecha, la hora y el número de personas.

**Dónde puede fallar.** Al cambiar el horario, el cliente puede perder una oferta sin darse cuenta. También existe el riesgo de que el calendario de reservas siga abierto durante las vacaciones del establecimiento, como relata una de las opiniones revisadas.

**Qué aplicaríamos.** Si un cambio afecta al descuento, mostrar el nuevo precio antes de confirmar. El restaurante podrá bloquear fechas de cierre y consultar las reservas afectadas para avisar a los clientes.

## 5. Minería de opiniones · Review Mining

Se buscaron en Trustpilot comentarios que describieran una incidencia concreta. Las siguientes entradas resumen las experiencias publicadas. Los enlaces apuntan a páginas de reseñas cuya posición puede cambiar al publicarse nuevas opiniones.

| Fuente | Experiencia relatada | Decisión para MARINA360 |
|---|---|---|
| [Parclick · página 9](https://es.trustpilot.com/review/parclick.com?page=9) | Un conductor encontró el aparcamiento lleno y no pudo acceder ni esperar a que saliera otro vehículo. | Ofrecer asistencia desde el justificante y mostrar aparcamientos cercanos con plazas disponibles. |
| [Parclick · página 4](https://es.trustpilot.com/review/parclick.com?page=4) | Una persona consultó la web del aparcamiento, lo vio completo y cuestionó el cargo por cancelar dos horas antes. | Distinguir el cupo para reservas del acceso sin reserva y explicar las posibles penalizaciones antes de cancelar. |
| [Click&Boat · página 5](https://es.trustpilot.com/review/www.clickandboat.com?page=5) | El cliente esperaba recuperar todo el importe. La empresa explicó que, en ese caso, se devolvía el alquiler y se retenían la comisión y los gastos de servicio. | Mostrar el importe exacto que se devolverá antes de que el usuario acepte la cancelación. |
| [TheFork · página 9](https://es.trustpilot.com/review/thefork.com?page=9) | Un grupo llegó al restaurante La Chula el 15 de agosto y lo encontró cerrado por vacaciones pese a haber reservado. | Permitir cierres excepcionales y avisar a quienes ya tengan una reserva ese día. |

### Interpretación

Las dos quejas sobre aparcamiento parecen similares, pero requieren respuestas distintas. Un conductor ya estaba en la entrada y necesitaba ayuda inmediata. El otro consultó la disponibilidad antes de llegar y necesitaba saber si su plaza seguía garantizada. Por eso el aviso «Completo» debe aclarar si afecta también a las reservas existentes.

Las opiniones sobre restauración y alquiler indican en qué momento presentar la información. Los cierres deben comunicarse antes del desplazamiento y los importes no reembolsables deben conocerse antes de pagar.

## 6. Aplicación al proyecto

### Ejemplo de una salida de pesca

1. Laura busca una embarcación para cuatro personas el sábado de 10:00 a 14:00. Envía la solicitud y ve que está pendiente.
2. Consulta aparcamientos para ese mismo día. El sistema conserva la fecha y le permite elegir una entrada a las 9:30 para llegar al embarcadero con tiempo.
3. Cuando la empresa acepta el alquiler, Laura recibe el aviso y confirma el aparcamiento. En «Mis reservas» aparecen ambos servicios con sus horarios y referencias independientes.
4. Si el alquiler se cancela, la web le recuerda que el aparcamiento sigue activo. Laura puede consultar cuánto recuperaría antes de decidir si lo cancela también.

### Cómo comprobar el diseño en el prototipo

| Prueba | Criterio de éxito |
|---|---|
| Enviar una solicitud de amarre | La persona identifica sin ayuda si ya tiene plaza y quién debe responder. |
| Cancelar un alquiler con gastos | Antes de aceptar, puede indicar la cantidad exacta que recuperará. |
| Llegar a un aparcamiento con la barrera bloqueada | Encuentra el contacto de asistencia desde el justificante sin volver a buscar el aparcamiento. |
| Marcar un cierre por vacaciones desde el panel de empresa | El responsable identifica las reservas afectadas y comprueba que esas fechas dejan de ofrecerse. |

## 7. Conclusión

La principal oportunidad de MARINA360 está en coordinar los servicios de una misma visita al puerto. Compartir la fecha ahorra pasos, pero cada empresa debe confirmar su disponibilidad y establecer sus propias condiciones.

La decisión central de diseño es reunir los servicios en «Mis reservas» con un estado, un horario y unas condiciones visibles para cada uno. Así, cuando cambia una parte del plan, el cliente puede ver qué sigue reservado y actuar antes de desplazarse al puerto.

