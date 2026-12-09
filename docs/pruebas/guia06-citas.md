# Pruebas del módulo Citas (Guía 06)

Fecha: 09/12/2026 · Responsable: Carlos Olivera

Base de partida: `php artisan migrate:fresh --seed` (zona horaria `America/Lima`).
Los casos se verificaron con peticiones HTTP automatizadas (PHPUnit contra PostgreSQL,
con transacciones que se revierten) usando las cuentas de recepción y de la Dra. Huamán.

| Caso | Resultado | Observación |
|------|-----------|-------------|
| CP01 | OK        | /citas paginado de 15; «Citas de hoy» filtra por la fecha actual |
| CP02 | OK        | Filtros de estado y profesional combinables |
| CP03 | OK        | La búsqueda por apellido devuelve solo citas de ese paciente |
| CP04 | OK        | El médico solo ve sus citas; sin filtro Profesional ni «+ Programar cita» |
| CP05 | OK        | Errores en paciente, profesional, fecha, hora y motivo |
| CP06 | OK        | «La cita debe programarse en una fecha y hora futura.» |
| CP07 | OK        | Hora 08:17: «Selecciona una hora de la lista…» |
| CP08 | OK        | Profesional inactivo: «…está inactivo y no puede recibir citas»; no aparece en el selector |
| CP09 | OK        | Cita en estado Pendiente; fin = inicio + 30 min |
| CP10 | OK        | «El profesional ya tiene una cita que se cruza con ese horario.» |
| CP11 | OK        | «El paciente ya tiene una cita que se cruza con ese horario.» |
| CP12 | OK        | La hora contigua (09:30 tras 09:00) se guarda |
| CP13 | OK        | Tras cancelar, el mismo turno se acepta |
| CP14 | OK        | Confirmada; solo queda «Cancelar cita» |
| CP15 | OK        | Cancelada; sin botones de estado ni Editar |
| CP16 | OK        | /citas/ID/edit de una cancelada redirige con «Una cita atendida o cancelada ya no se puede editar.» |
| CP17 | OK        | Editar sin cambios guarda sin falso cruce |
| CP18 | OK        | El médico confirma una cita suya; no ve Editar |
| CP19 | OK        | Cita ajena: 403 «Esta cita no pertenece a tu agenda.» |
| CP20 | OK        | /citas/create responde 403 al médico |
| CP21 | OK        | /agenda?medico=otro sigue mostrando su propia agenda (8 turnos) |
| CP22 | OK        | Recepción cambia de profesional y de día; fecha en español |
| CP23 | OK        | «Programar» abre el formulario con profesional, fecha y hora precargados |
| CP24 | OK        | Con el profesional desactivado, la edición exige elegir otro (RN04) |
