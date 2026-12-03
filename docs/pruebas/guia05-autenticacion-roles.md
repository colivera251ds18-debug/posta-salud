# Pruebas de autenticación y roles (Guía 05)

Fecha: 03/12/2026 · Responsable: Carlos Olivera

Base de partida: `php artisan migrate:fresh --seed`.

| Caso | Resultado | Observación |
|------|-----------|-------------|
| CP01 | OK        | Entra al inicio; el menú muestra «Administrador» y el botón Salir |
| CP02 | OK        | «Correo o contraseña incorrectos.» y conserva el correo |
| CP03 | OK        | Mismo mensaje que CP02 |
| CP04 | OK        | «Escribe tu correo electrónico.» y «Escribe tu contraseña.» |
| CP05 | OK        | Cinco intentos con mensaje; el sexto responde 429 |
| CP06 | OK        | Redirige a /login y, al ingresar, vuelve a /pacientes |
| CP07 | OK        | /login redirige al inicio |
| CP08 | OK        | Después de Salir, /pacientes pide ingresar |
| CP09 | OK        | «Paciente registrado correctamente.» |
| CP10 | OK        | 403 en /personal-medico y en /usuarios |
| CP11 | OK        | Sin botón Eliminar; una petición DELETE forzada responde 403 |
| CP12 | OK        | Solo lectura: sin Registrar, Editar ni Eliminar |
| CP13 | OK        | /pacientes/create responde 403 |
| CP14 | OK        | «Paciente eliminado.»; quedan 40 |
| CP15 | OK        | «La contraseña debe tener al menos 8 caracteres.» |
| CP16 | OK        | El usuario creado (recepción) ingresa y no ve Personal médico ni Usuarios |
| CP17 | OK        | Editado sin escribir clave; sigue entrando con la anterior |
| CP18 | OK        | «No puedes cambiar tu propio rol.»; sin botón Eliminar en su propia fila |
| CP19 | OK        | Las rutas muestran el middleware de rol según la matriz |
