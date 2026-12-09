# Memoria del proyecto · Posta de Salud

Registro de lo implementado en cada guía, para retomar el trabajo sin releer todo el código.

---

## Guía 06 · Módulo Citas (09/12/2026)

**Requerimientos:** RF10 Programar cita · RF11 Rechazar cruces · RF12 Cambiar estado · RF13 Agenda del día · RN02 · RN03 · RN04 · RN06 (RN05 preparada para la Guía 07).

### Decisiones tomadas antes de ejecutar
- 7 commits, uno por bloque (A–G), con `git push` después de cada uno.
- Se ejecutó `php artisan migrate:fresh --seed` (paso A.1 y bloque G).
- `docs/Guia_Consolidada_Alquiler_de_Canchas.docx` (otro proyecto) se dejó **fuera** de los commits.
- `config/app.php` ya tenía `America/Lima` fijo; ahora lee `env('APP_TIMEZONE', 'America/Lima')` y se agregó `APP_TIMEZONE=America/Lima` a `.env` y `.env.example`.

### Bloque A · Modelo Cita y zona horaria
- `app/Models/Cita.php`: constantes `DURACION_MINUTOS` (30), `INICIO_JORNADA` (08:00), `FIN_JORNADA` (12:00), `ESTADOS`, `ACTIVAS`, `TRANSICIONES`, `ACCIONES`.
- Métodos: `turnos()` (8 turnos 08:00–11:30), `esEditable()` (RN06), `transicionesPermitidas()`.
- Scopes: `activas`, `delDia`, `queSeCruzan` (intervalo `[inicio, fin)` con `<` y `>` estrictos, excluye canceladas), `visiblesPara` (médico → solo sus citas; `?? 0` evita `IS NULL`).
- Componente `resources/views/components/estado-cita.blade.php` + estilos `.est-*` en el layout.

### Bloque B · Rutas y listado (RF13)
- `CitaController` (resource, sin `destroy`: las citas se cancelan, no se eliminan) + `StoreCitaRequest`, `UpdateCitaRequest` y la base `CitaRequest`.
- Rutas: `create/store/edit/update` en el grupo `rol:administrador,recepcion`; `PATCH citas/{cita}/estado` (`citas.estado`) e `index/show` al final del grupo `auth` (create se registra antes que show).
- `index()`: filtros fecha, estado, profesional y paciente (`whereHas` + `ilike`), `with()` contra N+1, `paginate(15)->withQueryString()`.
- Vista `citas/index.blade.php`; el menú «Citas» ya apunta a `citas.index`.

### Bloque C · Programar cita (RF10, RN03, RN04)
- `CitaRequest`: `prepareForValidation()` une `fecha` + `hora` en `fecha_hora`; reglas `Rule::in(Cita::turnos())`, `after:now` (RN03), `Rule::exists('personal_medico','id')->where('activo', true)` (RN04); mensajes en español.
- `create()`/`store()` con helpers privados `datosFormulario()` y `datosDe()` (calcula `fecha_hora_fin = inicio + 30 min`).
- Vistas `citas/_form.blade.php` y `citas/create.blade.php`; botón «Programar cita» en la ficha del paciente (admin y recepción).

### Bloque D · Cruces de horario (RF11, RN02)
- `CitaRequest::withValidator()` con `$validator->after()`: si no hay otros errores, busca cruces por profesional y por paciente con `queSeCruzan`, excluyendo la propia cita al editar (`whereKeyNot`).
- Límite conocido: dos guardados simultáneos podrían pasar ambos; mejora futura = restricción `EXCLUDE USING gist` en PostgreSQL.

### Bloque E · Ficha, edición y estados (RF12, RN06)
- `app/Policies/CitaPolicy.php`: `view` y `cambiarEstado`; admin/recepción siempre, médico solo si la cita es suya; si no, `Response::deny('Esta cita no pertenece a tu agenda.')`.
- Controlador: `show()` (Gate), `edit()`/`update()` (bloquean citas no editables), `cambiarEstado()` (valida contra `TRANSICIONES`), `rechazarEdicion()`.
- Vistas `citas/show.blade.php` (botones por transición con `@can`) y `citas/edit.blade.php`.

### Bloque F · Agenda del día (RF13)
- `AgendaController@index`: el médico siempre ve su agenda (ignora `?medico=`); recepción/admin eligen profesional y día. Citas no canceladas indexadas con `keyBy('H:i')`.
- Vista `agenda/index.blade.php` con día anterior/siguiente, fecha en español y enlace «Programar» solo en turnos libres futuros.
- Ruta `GET agenda` (`agenda`), enlace «Agenda» en el menú y «Ver agenda» en la ficha del personal médico.

### Bloque G · Prueba integral
- 24 casos (CP01–CP24) en OK: `docs/pruebas/guia06-citas.md`.
- Verificación con pruebas HTTP de PHPUnit contra PostgreSQL (transacciones revertidas) después de `migrate:fresh --seed`; `php artisan test` del proyecto también pasa.
- README: matriz de permisos de citas y reglas RN02, RN03, RN04, RN06.

### Commits de la guía
1. `feat: agrega reglas de negocio al modelo Cita y zona horaria`
2. `feat: lista citas con filtros combinados (RF13)`
3. `feat: programa citas con validacion de fecha y profesional activo (RF10)`
4. `feat: rechaza citas que se cruzan por profesional o paciente (RF11)`
5. `feat: agrega ficha, edicion y cambio de estado de citas con policy (RF12, RN06)`
6. `feat: agrega agenda del dia por profesional (RF13)`
7. `docs: registra pruebas del modulo de citas` (incluye este memory.md)

### Pendiente para la Guía 07
- Registrar la atención: pasará la cita a `atendida` (RN05) y la bloqueará (RN06).
- Reflexión de la guía: hoy una cita cancelada no se puede «descancelar»; habría que agregar `'cancelada' => ['pendiente']` en `TRANSICIONES` y volver a validar cruces (RN02) al reactivarla.
