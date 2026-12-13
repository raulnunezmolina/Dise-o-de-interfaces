# MARINA360 · Sistema de diseño

<p align="center">
  <img src="./logo-marina360.png" alt="Logotipo de MARINA360" width="420">
</p>

**Proyecto final de DAW · Tarea 1.8**

MARINA360 reúne los servicios de un puerto deportivo. Un visitante puede consultar dónde aparcar, buscar un restaurante o reservar una embarcación. La interfaz debe permitirle distinguir de un vistazo qué servicio está consultando, para qué fecha y si su reserva está confirmada.

## 1. Identidad de marca y logotipo

El logotipo de **MARINA360** combina un velero, una onda y un círculo abierto en tonos azul marino y turquesa. El eslogan **TODO EL PUERTO, EN UNA SOLA EXPERIENCIA** comunica la integración de los servicios portuarios en una única plataforma.

| Aplicación | Tratamiento |
|---|---|
| Cabecera sobre blanco | Usar el logotipo completo original. |
| Cabecera sobre fondo oscuro | Utilizar un fondo claro de apoyo para mantener legibles el nombre y el eslogan. |
| Espacio reducido | Usar el isotipo del velero si el texto deja de leerse. El enlace mantiene el nombre accesible «MARINA360, inicio». |
| Área de protección | Reservar 16 px libres alrededor del conjunto y mantener sus proporciones al escalarlo. |

**Voz de la marca.** Usamos frases cortas y verbos concretos. «Consultar amarres» abre una búsqueda. «Confirmar reserva» compromete una plaza. «Amarre reservado» aparece cuando la operación ha terminado. Así, cada texto indica qué va a ocurrir o qué acaba de suceder.

## 2. Guía de estilo

### Color

| Color | Código | Aplicación |
|---|---|---|
| Azul marino | `#102F46` | Cabecera y logotipo principal |
| Turquesa oscuro | `#086B80` | Botón principal con texto blanco, enlaces y foco de teclado |
| Menta | `#D9F0ED` | Fondo del resumen de reserva, con texto oscuro |
| Gris niebla / blanco | `#F3F7F8` / `#FFFFFF` | Fondo general y superficie de las tarjetas |
| Azul tinta / gris pizarra | `#18364A` / `#526777` | Texto principal y explicaciones auxiliares |
| Gris claro | `#D4E1E5` | Separadores entre bloques |
| Rojo | `#B42318` | Borde de campo inválido y mensaje de corrección |
| Verde | `#166534` | Texto «Confirmada» junto a una marca de verificación |
| Ámbar oscuro | `#92400E` | Texto «Pendiente de confirmación» |

### Tipografía y espaciado

| Elemento | Fuente y tamaño | Ejemplo |
|---|---|---|
| Título de página | Montserrat, 40 px, negrita | Reservar un amarre |
| Título de sección | Montserrat, 28 px, seminegrita | Disponibilidad |
| Título de tarjeta | Montserrat, 20 px, seminegrita | Amarre de tránsito |
| Texto y campos | Inter, 16 px, interlineado de 24 px | Fecha de llegada |
| Ayuda y estados | Inter, 14 px, interlineado de 20 px | Recibirás la confirmación por correo. |

Si las fuentes no están disponibles, se utiliza `system-ui, sans-serif`. Aplicamos **4 px** entre etiqueta y ayuda, **8 px** entre icono y texto, **16 px** entre campos, **24 px** de relleno en tarjetas y **32 px** entre grupos. Las secciones principales se separan **48 px** en móvil y **64 px** en escritorio.

### Componentes

- **Botones.** La acción principal lleva fondo turquesa y texto blanco. La secundaria tiene fondo blanco y borde turquesa. En el paso final de una reserva, «Confirmar reserva» es la acción principal y «Volver a las fechas» es la secundaria. Altura mínima de 44 px y radio de 8 px.
- **Formularios.** Cada campo conserva una etiqueta visible al escribir. El foco de teclado se identifica con un contorno de 2 px separado del borde. Los errores aparecen bajo el campo correspondiente y explican cómo corregirlo.
- **Tarjetas.** Fondo blanco, radio de 12 px y orden de lectura constante: servicio, datos relevantes, estado y acción. En móvil se apilan en una columna.
- **Acciones destructivas.** Antes de cancelar un amarre mostramos su fecha y referencia. El diálogo ofrece «Conservar reserva» y «Sí, cancelar reserva».

## 3. Diseño defensivo y patrones

### Página 404 · Enlace a un servicio retirado

> **404 · No encontramos este servicio**  
> Puede que la empresa haya retirado la oferta o que el enlace esté incompleto.  
> **Ver servicios del puerto** · Volver al inicio

El código queda en segundo plano. La acción principal lleva al catálogo, donde el visitante puede continuar la búsqueda.

### Formulario · Alta de cliente

| Campo | Entrada de ejemplo | Aspecto y mensaje junto al campo |
|---|---|---|
| Correo electrónico | `raul@` | Borde rojo · **Revisa el correo.** Escribe la dirección completa, por ejemplo, nombre@dominio.es. |
| Contraseña | `••••` | Borde rojo · **Usa al menos 8 caracteres.** |

Al enviar el formulario, el foco pasa al primer campo inválido. Se conservan los datos introducidos. Cada campo erróneo utiliza `aria-invalid` y se vincula a su mensaje mediante `aria-describedby`. Al corregirlo, desaparecen su aviso y su borde rojo.

### Carga · Consulta de amarres

> **Consultando amarres disponibles…**  
> Llegada: 15 de junio · Salida: 17 de junio

Se mantienen visibles las fechas y se muestra un indicador junto al mensaje. Mientras dura la consulta se desactiva el envío repetido. El cambio se anuncia mediante `role="status"`. Si el usuario prefiere movimiento reducido, el indicador permanece estático. La consulta termina en uno de estos estados:

| Resultado | Mensaje visible | Siguiente acción |
|---|---|---|
| Hay plazas | «Hay 3 amarres disponibles para tus fechas». | Ver amarres |
| Sin plazas | «Los amarres están completos del 15 al 17 de junio». | Cambiar fechas, conservando el resto de filtros |
| Fallo de conexión | «No hemos podido consultar la disponibilidad». | Reintentar con las mismas fechas |

### Confirmación · Evitar reservas duplicadas

> **✓ Reserva confirmada**  
> Amarre de tránsito · Del 15 al 17 de junio  
> Referencia de ejemplo: PM-1042  
> **Ver mis reservas**

La confirmación aparece al recibir la referencia del servidor. Si la conexión se interrumpe después de pulsar «Confirmar reserva», mostramos «Estamos comprobando si tu reserva se ha registrado» y ofrecemos **Consultar mis reservas**. Así se evita que el cliente reserve dos veces al intentar recuperarse del error.
