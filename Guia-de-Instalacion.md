Manual de Usuario – Sistema de Gestión de Citas y Talleres
1. Introducción
Este sistema es una aplicación de escritorio desarrollada en Java con arquitectura MVC (Modelo–Vista–Controlador). Permite gestionar:
Citas
Clientes
Trajes
Talleres
Empleados (maestros, oficiales y aprendices)
El sistema está orientado a un entorno de trabajo tipo taller de confección o diseño, donde se organizan citas de trabajo y se asignan empleados.

2. Tipos de usuario
El sistema distingue tres roles principales:
Maestro
Acceso completo al sistema
Puede crear, editar y eliminar citas
Gestiona clientes, trajes y talleres
Oficial
Permisos similares al maestro pero más limitados
Puede gestionar citas y consultar información
Aprendiz
Solo lectura
Puede ver citas, talleres y su información personal
No puede crear ni modificar datos

3. Inicio de sesión
Pantalla de login
El usuario introduce:
Usuario
Contraseña
El sistema valida los datos contra la base de datos de empleados.
Si las credenciales son correctas:
Se abre la ventana principal según el rol del empleado
Si son incorrectas:
Se muestra un mensaje de error

<img width="304" height="461" alt="{3344BB43-F4CB-419B-ADFD-25FB18A9AC71}" src="https://github.com/user-attachments/assets/fa2da22c-3600-43c5-868e-e2a894347352" />


4. Pantalla principal (según rol)
Aprendiz
Muestra un panel con:
Total de citas
Citas del usuario
Talleres disponibles
Próximas citas
Accesos:
Lista de citas (solo lectura)
Lista de talleres (solo lectura)
Cerrar sesión

<img width="301" height="159" alt="{B493F69D-214A-499C-B784-4E345F95DEDE}" src="https://github.com/user-attachments/assets/8768e55f-4897-44c1-8483-b30d0f2892e0" />


5. Gestión de citas
Lista de citas
Desde aquí se puede:
Ver todas las citas
Filtrar por tipo:
Diseño
Costura
Pruebas
Buscar por cliente o fecha
Ver detalles
Editar cita
Eliminar cita
Crear nueva cita
Filtros
Los filtros funcionan según el tipo de taller asociado a la cita.

<img width="303" height="161" alt="{C080B436-1C60-4F5C-8675-785DBF038FB8}" src="https://github.com/user-attachments/assets/f9394064-44d9-4a70-99fd-648e55e306ef" />


Nueva cita
El proceso se divide en dos fases:
Fase 1
Se introducen:
Fecha
Hora
Duración
Cliente
Traje
Taller
Oficial responsable

<img width="217" height="233" alt="{A7803F93-54A8-4A56-9978-5B96AB6E03F9}" src="https://github.com/user-attachments/assets/5ffc9f6b-d545-4254-a698-965b4f1dbc5a" />


Fase 2
Se asignan:
Hasta 2 aprendices

<img width="224" height="238" alt="{FBF21B0B-6367-409B-BCFC-314B39BDD7B4}" src="https://github.com/user-attachments/assets/868360a0-6361-4dec-ac75-8f6f01ef13d6" />


⚠ Validaciones importantes
El sistema no permite:
Fechas anteriores a hoy
Horas pasadas si la cita es hoy
Campos vacíos
Duración ≤ 0

 Guardar cita
Al guardar:
Se inserta o actualiza la cita en la base de datos
Se asignan aprendices
Se actualiza la lista de citas automáticamente

<img width="308" height="35" alt="{EF27D7FF-4C2F-4B4E-85B8-F43DB29ABFDA}" src="https://github.com/user-attachments/assets/eebf387c-e9e5-4f52-8664-833489b25e29" />


6. Gestión de clientes
Detalle de cliente
Se muestra:
Nombre
Tipo de héroe
Superpoder
Color
Lista de trajes asociados

Gestión de trajes
Desde un cliente se puede:
Crear traje
Editar traje
Eliminar traje

<img width="301" height="157" alt="{9AABE320-9728-47AB-961F-73F4B68E4F9B}" src="https://github.com/user-attachments/assets/069635a0-da25-4380-ac31-180d71bbc48a" />


7. Gestión de trajes
Crear traje
Se debe introducir:
Nombre
Estado
Estados típicos:
Diseño
En proceso
Terminado

Editar traje
Permite modificar:
Nombre
Estado

Eliminar traje
⚠ Importante:
Si se elimina un traje, se eliminan también citas asociadas

<img width="260" height="229" alt="{58CD761F-495E-4AEA-8603-E2C91DFEE38B}" src="https://github.com/user-attachments/assets/f59cff61-5c0c-4715-83e4-7e3669b0c993" />


8. Gestión de talleres
Lista de talleres
Se pueden visualizar:
Nombre
Tipo de taller:
Diseño
Costura
Pruebas

<img width="304" height="174" alt="{565D97A3-83BD-419D-89A7-2E68A46097D4}" src="https://github.com/user-attachments/assets/1c363fbe-66d1-4963-aa92-7380ffe1dced" />


9. Detalle de citas
Al abrir una cita se muestra:
Fecha
Hora
Duración
Cliente (nombre)
Traje (nombre)
Taller (nombre + tipo)
Oficial responsable
Aprendices asignados
Ya no se muestran IDs, solo nombres legibles.

<img width="257" height="300" alt="{5594841E-B60F-4941-8C49-0E00F4AB8666}" src="https://github.com/user-attachments/assets/69fca719-a327-42cb-a23f-16c30a7472d4" />


10. Lógica de negocio importante
Resolución de nombres
El sistema traduce IDs a nombres para:
Clientes
Empleados
Trajes
Talleres
Esto mejora la usabilidad de la aplicación.

Recarga de datos
Cada cambio importante:
Inserción
Eliminación
Edición
provoca una recarga automática de datos desde la base de datos.

11. Navegación
El sistema permite volver a la pantalla anterior según el rol:
Maestro → VentanaMaestro
Oficial → VentanaOficial
Aprendiz → VentanaAprendiz

12. Cierre de sesión
Al cerrar sesión:
Se cierra la conexión con la base de datos
Se vuelve a la pantalla de login

13. Mensajes del sistema
El sistema muestra mensajes para:
Confirmación de operaciones
Errores de validación
Avisos de selección obligatoria
Confirmación de eliminación

<img width="307" height="198" alt="{0331D44B-12B8-42EF-AB85-CCA0CAB70E48}" src="https://github.com/user-attachments/assets/b586b1c6-2c86-45a3-9472-04d6b725546d" />


14. Reglas importantes del sistema
Una cita debe tener al menos un aprendiz asignado
Un traje pertenece a un cliente
Un taller determina el tipo de cita
Las citas pueden tener máximo 2 aprendices
El sistema evita datos inconsistentes en tiempo real
