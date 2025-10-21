# Taller: Gestión de Usuarios y Privilegios en MySQL
Sistema de Ecommerce Zapatos


### Objetivo

Implementar un esquema de usuarios en MySQL que gestione de forma segura los distintos niveles de acceso en el sistema Ecommerce Zapatos, asignando privilegios específicos según el rol y las responsabilidades de cada usuario, aplicando límites de consultas y el uso de procedimientos y funciones.

### ⚙️ 1. Creación de usuarios

Cada usuario se crea con el comando CREATE USER, indicando su nombre, el host desde donde puede conectarse ('%' significa cualquier IP) y su contraseña.


👑 2. Asignación de privilegios
🧑‍💼 Usuario: admin

Responsabilidades:

Administración completa del sistema.

Gestión de usuarios y configuración de replicación.

Privilegios otorgados:

GRANT ALL PRIVILEGES ON *.* TO 'admin'@'%' WITH GRANT OPTION;


WITH GRANT OPTION permite al usuario otorgar los mismos privilegios a otros usuarios.
*.* indica acceso total a todas las bases de datos y tablas del servidor.

### Usuario: cajero

Responsabilidades:

Registrar pedidos y ventas en el punto de venta.


### Usuario: analista

Responsabilidades:

Generar reportes, consultar ventas y analizar productos más vendidos.


### Usuario: desarrollador

Responsabilidades:

Probar todas las funcionalidades del sistema.

Modificar estructuras durante las pruebas.


## 3. Limitación de consultas por hora

Se limita el número máximo de consultas por hora a 50 para todos los usuarios, excepto el desarrollador.



## 4. Procedimiento almacenado: Ver mis pedidos

Permite que los usuarios consulten únicamente sus propios pedidos mediante un procedimiento seguro.


## 5. Función: Calcular total mensual

Calcula el total de ventas en un mes determinado usando una función.


## 6. Aplicación de cambios

Finalmente, se actualizan los privilegios del servidor MySQL:

FLUSH PRIVILEGES;
