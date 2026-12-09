# Sistema web de la Posta de Salud Comunitaria

Proyecto integrador de DSI406 Tecnología Backend (Laravel + PostgreSQL).

## Requisitos
- PHP 8.3 o superior con pdo_pgsql
- Composer 2 y PostgreSQL

## Instalación
1. git clone https://github.com/colivera251ds18-debug/posta-salud.git
2. cd posta-salud
3. composer install
4. copy .env.example .env   (y completar DB_PASSWORD)
5. php artisan key:generate
6. Crear la base de datos posta_salud en PostgreSQL
7. php artisan migrate
8. php artisan serve

Autor: Carlos Olivera

## Datos de prueba
Comando: php artisan migrate:fresh --seed

| Usuario               | Rol             | Contraseña |
|-----------------------|-----------------|------------|
| admin@posta.test      | administrador   | password   |
| medico@posta.test     | personal_medico | password   |
| recepcion@posta.test  | recepcion       | password   |


## Permisos por rol

| Acción                       | Administrador | Personal médico | Recepción |
|------------------------------|:-------------:|:---------------:|:---------:|
| Iniciar y cerrar sesión      | ✔             | ✔               | ✔         |
| Listar y ver pacientes       | ✔             | ✔               | ✔         |
| Registrar y editar pacientes | ✔             | ✖               | ✔         |
| Eliminar pacientes           | ✔             | ✖               | ✖         |
| Gestionar personal médico    | ✔             | ✖               | ✖         |
| Gestionar usuarios y roles   | ✔             | ✖               | ✖         |

## Permisos sobre citas (Guía 06)

| Acción                        | Administrador        | Personal médico   | Recepción            | RF / RN              |
|-------------------------------|:--------------------:|:-----------------:|:--------------------:|----------------------|
| Ver citas (listado y ficha)   | ✔ todas              | ✔ solo las suyas  | ✔ todas              | RF13                 |
| Programar y editar citas      | ✔                    | ✖                 | ✔                    | RF10, RN02–RN04, RN06|
| Confirmar o cancelar          | ✔                    | ✔ solo las suyas  | ✔                    | RF12                 |
| Consultar la agenda del día   | ✔ cualquier profesional | ✔ la suya      | ✔ cualquier profesional | RF13              |

## Reglas de negocio implementadas en citas

- **RN02** · Cada cita dura 30 minutos (`Cita::DURACION_MINUTOS`), en turnos de 08:00 a 11:30. Un profesional o un paciente no pueden tener dos citas que se crucen; las canceladas no ocupan horario y las citas contiguas sí se permiten.
- **RN03** · Solo se programan citas en fecha y hora futura (zona horaria `America/Lima`).
- **RN04** · Solo un profesional activo puede recibir citas.
- **RN06** · Una cita atendida o cancelada ya no se edita ni cambia de estado (tabla `Cita::TRANSICIONES`).
