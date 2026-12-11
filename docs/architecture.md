# Arquitectura acordada para el MVP

## Componentes

- `apps/web`: interfaz React con Vike y TypeScript estricto.
- `apps/api`: API HTTP con Hono sobre Bun; la clave de OpenAI y las llamadas al modelo permanecen del lado servidor.
- `packages/contracts`: esquemas Zod para validar las notas de entrada y la respuesta estructurada.
- `localStorage`: almacenamiento local de las minutas generadas/editadas; no se agrega base de datos.

## Flujo previsto

1. La persona pega notas en español o inglés y elige `Auto`, `Español` o `English` como idioma de salida.
2. La interfaz envía la entrada a la API Hono.
3. La API valida la entrada con el contrato compartido y usa Vercel AI SDK con el proveedor de OpenAI para llamar a la OpenAI API mediante una API key del entorno servidor.
4. La respuesta estructurada se valida con Zod; la salida conserva el idioma de entrada en `Auto`.
5. La interfaz permite revisar y editar el resumen, acuerdos y tareas, y guarda la minuta final en `localStorage`.

## Decisiones acordadas y pendientes

- Proveedor: OpenAI API para generar minutas mediante una API key configurada como secreto del servidor.
- Modelo específico de OpenAI: pendiente de confirmación antes de integrar la generación.
- Persistencia: guardar en `localStorage` la minuta generada y editada; no guardar las notas originales como texto fuente.
- Alcance local: la minuta queda disponible en el mismo navegador/origen y no se sincroniza entre dispositivos. El hosting en la nube y SSO quedan para una versión futura.
- Datos: usar ejemplos sintéticos. Las notas reales requieren aprobación del equipo y del mentor.

## Seguridad y límites

- La API key nunca se incluye en el navegador, `localStorage`, logs ni Git.
- No registrar el texto completo de las notas.
- La salida no debe inventar acuerdos, tareas, responsables ni fechas; representar datos ausentes como `null`.
- No agregar integraciones externas, persistencia en servidor ni hosting sin aprobación del equipo y del mentor.
