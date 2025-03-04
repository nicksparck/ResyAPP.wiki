## REQUERIMIENTOS FUNCIONALES

Descripcion de las funcionalidades
## Requerimiento 1: Gestión de Usuarios

| Código | Nombre Requerimiento | Descripción | Rol | Usuario Funcional |
| - | - | - | - | - |
| RQ-01 | Creación del Primer Administrador | Cuando la aplicación se abre por primera vez, el sistema pedirá la creación del primer usuario, que será automáticamente un administrador. Solo un administrador puede crear nuevos perfiles, asegurando que haya un control sobre quién accede al sistema. Para registrar a un administrador se necesitan los siguientes Datos Nombre, Apellido, cédula, Nombre de usuario, Contraseña.El sistema permitirá como máximo la existencia de tres administradores. Si ya existen tres, no se podrá registrar uno nuevo a menos que se elimine a uno de los actuales. | @user | Administrador |
| RQ-02 |Registro de Mesero y Administradores | Los administradores son los únicos que pueden registrar nuevos usuarios en el sistema. Para ello, deberán ingresar la información básica del mesero o del nuevo administrador (Nombre, Apellido, Cédula, nombre de usuario, rol  y contraseña). Una vez registrado, el mesero podrá iniciar sesión y comenzar a operar dentro de la aplicación. | @user | Administrador |
| RQ-03 | Autenticación de Usuarios | Cada mesero o administrador deberá iniciar sesión con su usuario y contraseña. Si las credenciales son correctas, accederán a la aplicación. En caso de error, se mostrará un mensaje indicando que los datos ingresados no son válidos y le pedirá volver a intentar. | Administrador| @user |
| RQ-04 | Eliminación de Usuarios |Solo los administradores tienen la capacidad de eliminar a un mesero o a otro administrador. Esta acción es irreversible y eliminará toda la información asociada al usuario en el sistema, a excepción del primer usuario creado (administrador) ya que este, estará grabado en el sistema y no se puede borrar.  | @user | Administrador |
| RQ-05 | Modificación de Usuarios  | Solo los administradores tienen la capacidad de eliminar a un mesero o a otro administrador. Esta acción es irreversible y eliminará toda la información asociada al usuario en el sistema, a excepción del primer usuario creado (administrador) ya que este, estará grabado en el sistema y no se puede borrar. | @user | Administrador |
| RQ-06 | Gestión de Roles | El sistema permite dos tipos de roles: *Administrador: Tiene control total sobre la aplicación, pudiendo gestionar usuarios, el menú y el inventario * Mesero: Puede consultar el menú, registrar pedidos y gestionar las ventas, pero no tiene acceso a la configuración del sistema | @user | Administrador |
| RQ-07 | Validación de Usuario Existente | Antes de registrar un nuevo mesero o administrador, el sistema verificará la cédula del usuario, si el usuario ya existe. En caso afirmativo, se mostrará un mensaje indicando que el usuario ya está registrado y que debe cambiar los datos del usuario a registrar. | @user| Cualquiera |

| | | | | |



