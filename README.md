# isma

Herramientas clínicas para traumatología infantil.

## Plantillas ortopédicas (index.html)

Indicación de plantillas ortopédicas con esquema dinámico.

- Datos del paciente (nombre, RUT con validación, edad, diagnóstico).
- Lateralidad: bilateral igual, ambos pies distinto, solo derecho o solo izquierdo.
- Plantillas siempre de largo completo. Elementos con medida en mm: realce posteromedial (cuña), realce posterolateral (tipo Coleman, desde la base del 5° metatarsiano), arco longitudinal medial, barra retrocapital, botón retrocapital, cuña de antepié (medial/lateral) y alza de talón.
- El esquema de la plantilla se actualiza en tiempo real.
- "Generar PDF / Imprimir" abre el diálogo de impresión (tamaño carta). Para PDF, elegir "Guardar como PDF".
- "Limpiar y comenzar de nuevo" borra todo.

No se guarda ni se envía ningún dato del paciente: todo ocurre en el navegador.

### Configuración

- **Médico tratante:** por defecto se imprimen los datos del Dr. Ismael Cañete Campos (objeto `DOCTOR_BASE` en `index.html`). Con el botón "Otro médico" se ingresan nombre, RUT y especialidad; se guardan solo en ese navegador y se recuerda la elección.
- **Lugar de atención:** UC CHRISTUS, Hospital Sótero del Río u "Otro lugar", donde se escribe el nombre de la institución y opcionalmente se sube un logo. La elección también se recuerda en el navegador.
- Firma: a mano sobre la línea, después de imprimir.
- Elementos de la plantilla: arreglo `ELEMENTS` en `index.html`.

## Pabellón Lunes (pabellon-lunes/)

Página de acceso con ícono para la app de lista de espera quirúrgica del pabellón de los lunes (Sótero del Río).
La app en sí corre en Google Apps Script y exige cuenta de Google autorizada; esta carpeta solo contiene el ícono,
el manifiesto y una página que redirige a la app cuando se abre desde la pantalla de inicio (`?abrir=1`). No contiene datos de pacientes.
