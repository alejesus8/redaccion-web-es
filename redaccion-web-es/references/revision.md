# Revisar y mantener los textos de un proyecto

## Dónde buscar

En Laravel: `lang/`, vistas Blade, componentes Livewire o Filament, Form Requests, excepciones, notificaciones, correos y archivos JS. En otros proyectos, los equivalentes.

## Orden de una revisión

1. Listar los textos visibles del módulo.
2. Revisar primero los de mayor impacto: errores, cobros, borrados y formularios.
3. Hacer inventario de términos y detectar nombres distintos para lo mismo.
4. Entregar la tabla de hallazgos y esperar aprobación antes de cambiar muchos archivos.
5. Aplicar los cambios aprobados.

## Formato del informe

| Archivo y línea | Texto actual | Propuesta | Motivo | Prioridad |
|---|---|---|---|---|

Prioridad:

- **Alta:** confunde, bloquea, promete algo falso o expone datos técnicos.
- **Media:** voz, trato o términos inconsistentes.
- **Baja:** estilo.

## Cuidado con el código

- Cambiar solo el texto. No tocar llaves de traducción, variables como `:attribute` o `{total}`, etiquetas HTML ni lógica.
- Buscar pruebas que comparen el texto exacto y avisar.
- Los textos nuevos van en los archivos de idioma, si el proyecto los usa.
- Si el texto depende de una cantidad, manejar singular y plural.

## Mantenimiento

- Al crear una función, escribir sus textos con estas reglas desde el inicio.
- Al cambiar una función, revisar que sus ayudas y mensajes sigan siendo ciertos.
- Agregar los términos nuevos al glosario.
