# Textos de interfaz

## Botones y enlaces

- Verbo en infinitivo y objeto: "Agregar producto".
- Evitar "Aceptar", "OK", "Enviar", "Sí" o "Clic aquí" cuando se pueda nombrar la acción.
- El enlace se entiende fuera de contexto: "Ver planes y precios" y no "Ver más".
- No usar el mismo verbo para dos acciones distintas en una pantalla.
- "Eliminar" borra para siempre. "Quitar" saca de una lista sin borrar.
- Ideal de 1 a 3 palabras.

## Errores

Responden en orden: qué pasó, por qué (solo si le sirve al usuario) y qué hacer.

| Tipo | Patrón | Dónde | Ejemplo |
|---|---|---|---|
| Validación | Qué debe tener el campo | Junto al campo | "Escriba un correo con @." |
| Sistema | Acción que falló. Solución. | Aviso o ventana | "No se pudo cargar el archivo. Inténtelo de nuevo." |
| Bloqueo | Qué no está disponible. Por qué. Qué hacer. | Pantalla completa | "Su plan venció. Renuévelo para volver a facturar." |
| Permiso | Beneficio. Permiso que se necesita. | Al usar la función | "Para leer el código de barras, permita usar la cámara." |

- No culpar. "La fecha debe ser posterior a hoy" y no "Fecha inválida".
- Nunca solo "Ocurrió un error" o "Algo salió mal". Si no se sabe la causa, ofrecer reintento y soporte.
- El código técnico va aparte y en segundo plano: "Si el problema sigue, informe el código 4021."
- Nunca mostrar excepciones, consultas SQL ni rutas del servidor.
- Si hay dinero o datos en juego, aclarar qué quedó a salvo, solo si es cierto: "No se hizo ningún cobro."
- Sin humor ni "Ups".

## Éxito

- Corto y concreto: "Pago registrado".
- Agregar el siguiente paso solo si existe: "Factura enviada. El cliente la recibirá en su correo."
- No celebrar acciones de rutina.

## Estados vacíos

| Caso | Qué hacer | Ejemplo |
|---|---|---|
| Primer uso | Explicar y dar la primera acción | "Aún no hay productos. Agregue el primero para empezar a vender." |
| Todo resuelto | Confirmar | "No tiene tareas pendientes." |
| Búsqueda sin resultados | Sugerir cómo ampliar | "No hay facturas con estos filtros. Borre los filtros." |
| Sin permiso | Decir a quién pedirlo | "No tiene acceso a los reportes. Pídalo al administrador." |

Una sola acción principal.

## Confirmaciones

- Solo para acciones que borran, cobran o no se pueden deshacer. Para lo demás, ofrecer "Deshacer".
- Título con la acción: "¿Anular la factura FE-120?"
- Efecto claro: "No se puede deshacer."
- Botones con el verbo: "Anular factura" y "Volver". Evitar "Cancelar" si la acción es cancelar algo.
- Las dos opciones pesan igual. No hacer sentir culpa a quien dice que no.

## Formularios

- Etiqueta corta y siempre visible: "Correo electrónico".
- El ejemplo dentro del campo no reemplaza la etiqueta: "nombre@empresa.com".
- Los requisitos se muestran antes de escribir: "Mínimo 8 caracteres."
- Si se pide un dato delicado, decir para qué se usa.
- Marcar lo opcional con "(opcional)".

## Ayudas y globos de información

- Dicen para qué sirve algo, no repiten su nombre.
- Máximo dos frases. Si hace falta más, enlazar una guía.
- Lo que el usuario necesita para no equivocarse no se esconde en un globo.

## Interruptores y casillas

- Nombrar lo que queda activado: "Recibir avisos por correo".
- Evitar la negación: no usar "No recibir correos".

## Avisos y notificaciones

- Primero el cambio: "Su reporte está listo".
- Con fecha u hora exacta, no "pronto".
- Si no sirve para actuar o decidir, no enviarlo.

## Procesos en curso

- Decir qué se está haciendo: "Generando el reporte…"
- Si tarda, avisar: "Puede tardar unos minutos. Puede seguir trabajando." (solo si es cierto)

## Primeros pasos

- Una función por paso, con opción de omitir.
- Mostrar el beneficio antes de pedir datos o permisos.
- Indicar el avance: "Paso 2 de 4".
- Menos de 30 palabras por pantalla.

## Largo orientativo

| Elemento | Máximo |
|---|---|
| Botón | 25 caracteres |
| Título | 50 caracteres |
| Error | 2 frases |
| Aviso | 2 frases |

Son guías. Si cortar quita claridad, gana la claridad.
