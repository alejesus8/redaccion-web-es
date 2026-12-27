---
name: redaccion-web-es
description: Escribe, revisa y mantiene textos en español para sitios y aplicaciones web. Úsala siempre que se cree o cambie un texto que verá un usuario, como botones, etiquetas, errores, ayudas, avisos, correos, estados vacíos, descripciones de funciones, páginas o blogs, también al tocar vistas, controladores, validaciones o archivos de idioma.
---

# Redacción web en español

Los textos los lee una persona que usa el producto. No vio el código, no estuvo en la conversación de desarrollo y muchas veces tiene prisa o un problema. Cada texto debe entenderse solo y ayudarle a seguir.

## Reglas obligatorias

Valen para todo texto visible, también al escribir código.

### 1. Sin rastro de la conversación

El texto describe el producto, no el trabajo que se hizo sobre él.

- No mencionar lo que se pidió, se cambió, se corrigió o se decidió.
- No usar "como pediste", "ahora puedes", "hemos agregado", "en lugar de", "esta versión".
- No explicar la implementación (base de datos, endpoint, caché, componente).
- No dejar notas, pendientes ni opciones alternativas dentro del texto.

Prueba: si alguien llega hoy y no sabe cómo se construyó el sistema, ¿el texto tiene sentido completo?

Las novedades solo se anuncian en los sitios creados para eso, como notas de versión o un aviso de novedades.

### 2. Lenguaje sencillo

- Palabras comunes. "Usar" y no "utilizar". "Antes de" y no "previo a".
- Una idea por frase. Máximo 20 palabras, y máximo 14 en errores y advertencias.
- Sin tecnicismos. Si el usuario necesita uno, explicarlo la primera vez.
- Los términos del oficio del usuario sí se usan (por ejemplo RIPS o CUPS en salud).

Lista de reemplazos en `references/lenguaje-sencillo.md`.

### 3. Puntuación

- Las pausas se marcan con punto o coma.
- Nunca punto y coma.
- Nunca raya ni guion para separar ideas.
- Dos puntos solo para abrir una lista, un ejemplo o un dato ("Total: $ 45.000").
- Máximo un signo de exclamación por flujo, y ninguno en errores.
- Sin puntos suspensivos, salvo en procesos en curso ("Guardando…").

Esto no aplica a la sintaxis del código.

### 4. Una sola voz

| Situación | Forma | Ejemplo |
|---|---|---|
| Botones, menús y enlaces | Infinitivo | "Guardar factura" |
| Instrucciones y ayudas | Imperativo, en usted | "Seleccione un cliente." |
| Resultados y estados | Impersonal | "Factura guardada" |
| Errores | Impersonal y luego la solución | "No se pudo guardar. Revise su conexión." |

- El sistema no habla en primera persona. Nada de "he", "voy a", "te explico", "nuestro sistema detectó".
- Trato por defecto: **usted**. Si el proyecto ya definió "tú" en `references/voz-y-tono.md`, usar "tú" en todo. Nunca mezclar.
- Excepción: en blogs, correos y páginas de la empresa se permite "nosotros" cuando habla la empresa.

### 5. Un nombre por cosa

Elegir un término y repetirlo. Si en el menú es "Cliente", en el formulario no puede ser "Comprador". Antes de escribir, buscar cómo se llama ya en el proyecto. El glosario vive en `references/voz-y-tono.md`.

### 6. No inventar

No prometer plazos, causas, cifras ni funciones que no estén confirmados en el código o por el responsable. Si no se conoce la causa de un error, no suponerla.

## Flujo de trabajo

1. **Ubicar el texto.** Quién lo lee, en qué pantalla, qué intenta hacer y cómo se siente.
2. **Verificar el hecho.** Leer el código para saber qué pasa en realidad.
3. **Escribir** con el patrón del tipo de texto.
4. **Recortar.** Quitar toda palabra que no aporte, sin volverlo telegráfico.
5. **Revisar** con la lista final.

## Patrones rápidos

| Elemento | Patrón | Ejemplo |
|---|---|---|
| Título | Sustantivo, mayúscula solo al inicio | "Datos de facturación" |
| Botón | Verbo y objeto | "Descargar reporte" |
| Error | Qué pasó. Cómo resolverlo. | "El archivo supera los 10 MB. Cargue uno más pequeño." |
| Éxito | Objeto y participio | "Cambios guardados" |
| Estado vacío | Qué falta. Qué hacer. | "Aún no hay clientes. Cree el primero." |
| Confirmación | Pregunta con la acción y su efecto | "¿Eliminar la factura? No se puede recuperar." |
| Ayuda | Para qué sirve o qué escribir | "Aparece en la factura del cliente." |

## Lista final

- [ ] Se entiende sin haber visto la conversación ni el código.
- [ ] No tiene punto y coma ni rayas.
- [ ] No tiene primera persona (salvo blog, correo o página de empresa).
- [ ] Usa el mismo trato y los mismos términos que el resto del sitio.
- [ ] No tiene tecnicismos sin explicar.
- [ ] Si hay un problema, dice cómo resolverlo.
- [ ] Todo lo que afirma es cierto.

## Referencias

| Archivo | Cuándo leerlo |
|---|---|
| `references/interfaz.md` | Botones, errores, formularios, avisos, vacíos, confirmaciones, ayudas |
| `references/paginas-blog-correos.md` | Páginas de funciones, blog, correos, títulos para buscadores |
| `references/lenguaje-sencillo.md` | Reemplazo de palabras, gramática y formatos de Colombia |
| `references/frases-artificiales.md` | Textos largos o revisión de textos que suenan a chat o a IA |
| `references/accesibilidad-y-legal.md` | Lectores de pantalla, consentimiento, textos legales |
| `references/voz-y-tono.md` | Trato, personalidad, glosario y tono según el momento |
| `references/revision.md` | Auditar o mantener los textos de un proyecto existente |
