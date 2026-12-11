# Alcance acordado del MVP

Este alcance refleja las decisiones del equipo para la primera versión de Minuta Clara. La implementación de funcionalidades seguirá el proceso de aprobación descrito en `AGENTS.md`.

## Incluye

- Pegar notas de reuniones en español o inglés.
- Generar un resumen breve, acuerdos y tareas explícitas.
- Usar por defecto el idioma detectado en las notas; ofrecer un selector `Auto`, `Español` o `English` para elegir la salida.
- Mostrar responsable y fecha solo cuando estén indicados en las notas; no inventar esos datos.
- Mantener editables el resumen, los acuerdos y las tareas, con evidencia textual para cada tarea cuando sea posible.
- Guardar la minuta generada y editada en `localStorage` para volver a abrirla en el mismo navegador. Las notas originales no se guardan como texto fuente; los fragmentos de evidencia que formen parte de una tarea sí pertenecen a la minuta.
- Permitir eliminar minutas guardadas. Los datos pueden desaparecer si el usuario borra el almacenamiento del navegador; no hay sincronización entre dispositivos.
- Generar mediante la OpenAI API con una API key del lado servidor. El modelo específico debe confirmarse antes de integrar la llamada.
- Usar ejemplos sintéticos durante el desarrollo y la demo inicial.

## Fuera del alcance inicial

- Base de datos, almacenamiento en servidor o sincronización entre usuarios/dispositivos.
- Hosting en la nube y autenticación SSO; se evaluarán en una versión futura.
- Integraciones con Teams, Outlook, calendarios o gestores de tareas.
- Grabación o transcripción automática de reuniones.
- Resúmenes distintos según el rol del lector.
- Asignación automática de responsables o fechas no mencionados.
- Uso de notas reales sin aprobación previa del equipo y del mentor.

## Seguridad y datos

- La API key se configura como secreto del servidor; nunca se incluye en el navegador, `localStorage` ni Git.
- La API no registra el texto completo de las notas.
- Las notas originales no se persisten en `localStorage`; solo se guarda la minuta resultante/editada.
- Los ejemplos iniciales son sintéticos. El uso de datos reales requiere aprobación del equipo y del mentor.

## Criterios iniciales de aceptación

- Las notas vacías o mayores a 20,000 caracteres se rechazan con un mensaje claro.
- La salida automática conserva español o inglés según el idioma de entrada; el selector permite pedir el otro idioma.
- Una fecha o responsable ausente se representa como `null`; la generación no inventa acuerdos ni tareas.
- La persona puede revisar y editar el borrador antes de guardarlo o copiarlo.
- Una minuta guardada se puede volver a abrir después de recargar la página y eliminar desde la interfaz.
- La clave no aparece en solicitudes del navegador, datos de `localStorage` ni logs.
