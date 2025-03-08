# REQUERIMIENTOS FUNCIONALES

## 1. Gestión de Usuarios
| Código | Descripción | Rol | Usuario Funcional |
| - | - | - | - |
| RQ-1.1  | Cuando la aplicación se abre por primera vez, el sistema pedirá la creación del primer usuario, que será automáticamente un administrador. Solo un administrador puede crear nuevos perfiles, asegurando que haya un control sobre quién accede al sistema. Para registrar a un administrador se necesitan los siguientes Datos:<br>* Nombre<br>* Apellido<br>* cédula<br>* Nombre de usuario<br>* Contraseña.<br>Él sistema permitirá como máximo la existencia de tres administradores. Si ya existen tres, no se podrá registrar uno nuevo a menos que se elimine a uno de los actuales. | Nicolas Cruz| Administrador |
| RQ-1.2 | Los administradores son los únicos que pueden registrar nuevos usuarios en el sistema. Para ello, deberán ingresar la información básica del mesero o del nuevo administrador (Nombre, Apellido, Cédula, nombre de usuario, rol  y contraseña). Una vez registrado, el mesero podrá iniciar sesión y comenzar a operar dentro de la aplicación. | Nicolas Cruz| Administrador |
| RQ-1.3 | Cada mesero o administrador deberá iniciar sesión con su usuario y contraseña. Si las credenciales son correctas, accederán a la aplicación. En caso de error, se mostrará un mensaje indicando que los datos ingresados no son válidos y le pedirá volver a intentar. | @user| administrador |
| RQ-1.4 |Solo los administradores tienen la capacidad de eliminar a un mesero o a otro administrador. Esta acción es irreversible y eliminará toda la información asociada al usuario en el sistema, a excepción del primer usuario creado (administrador) ya que este, estará grabado en el sistema y no se puede borrar.  | Nicolas Cruz| Administrador |
| RQ-1.5 | Solo los administradores tienen la capacidad de eliminar a un mesero o a otro administrador. Esta acción es irreversible y eliminará toda la información asociada al usuario en el sistema, a excepción del primer usuario creado (administrador) ya que este, estará grabado en el sistema y no se puede borrar. | Nicolas Cruz| Administrador |
| RQ-1.6 | El sistema permite dos tipos de roles:<br>**Administrador:** Tiene control total sobre la aplicación, pudiendo gestionar usuarios, el menú y el inventario<br>**Mesero:** Puede consultar el menú, registrar pedidos y gestionar las ventas, pero no tiene acceso a la configuración del sistema | Juan Manuel Bolivar Mojica | Administrador |
| RQ-1.7 | Antes de registrar un nuevo mesero o administrador, el sistema verificará la cédula del usuario, si el usuario ya existe. En caso afirmativo, se mostrará un mensaje indicando que el usuario ya está registrado y que debe cambiar los datos del usuario a registrar. | Juan Manuel Bolivar Mojica | Cualquiera |


## 2. Gestión de Menú
| Código | Descripción | Rol | Usuario Funcional |
| - | - | - | - |
| RQ-2.1 | Los meseros podrán visualizar el menú, donde se mostrarán todos los productos disponibles junto con sus descripciones, precios y disponibilidad. Si un producto no está disponible, el sistema lo indicará. | Juan Manuel Bolivar Mojica| Mesero |
| RQ-2.2 |Los administradores pueden agregar nuevos productos al menú. Para ello, deben ingresar el nombre del producto, su descripción, el precio y los ingredientes necesarios. |Juan Manuel Bolivar Mojica | Administrador |
| RQ-2.3 | El administrador puede eliminar productos del menú o modificar su información, como precio, descripción o ingredientes asociados. | Juan Manuel Bolivar Mojica | Administrador |
| RQ-2.4 |La aplicación debe generar un reporte con la lista de productos del menú, incluyendo su disponibilidad y los ingredientes requeridos para cada uno.  | Juan Manuel Bolivar Mojica | Mesero |
| RQ-2.5 | Si un combo no puede prepararse por falta de ingredientes en el inventario, el sistema debe notificar  al administrador qué ingrediente falta y preguntar si se desea continuar con la orden sin dicho ingrediente. | Juan Manuel Bolivar Mojica | Mesero |
| RQ-2.6 | Los meseros podrán visualizar los ingredientes de un producto  donde todos deben aparecer seleccionados, el mesero podrá desmarcar el producto que no desee el cliente en su pedido , en caso de que el usuario desee, eliminar algún ingrediente del combo por medio de una checkbox.Ejemplo:Si el Cliente solicita una hamburguesa Sencilla Sin Tomate <br><ul><li>- [x] Pan</li> <li>- [x] Carne</li><li>- [ ] Tomate</li> <li>- [x] Cebolla </li> <li> - [x] lechuga</li><li>- [x] Papas Francesas</li> <li> - [x] Maíz </li> <li> - [x] Tocineta </li> <li> - [x] Chorizo </li></ul> Valor: %15.000 COL | Nicolas Cruz| Mesero |
| RQ-2.7| Los meseros podrán visualizar los ingredientes de un producto donde todos deben aparecer sin seleccionar, en caso de que el cliente  desee  agregar  algún ingrediente al producto el mesero deberá seleccionarlo por medio de una checkbox.Ejemplo:Si el Cliente Solicito una orden extra de Tocineta y Carne <br><ul><li>- [ ] Pan $ 2.500 COL </li> <li>- [x] Carne $ 2.500 COL</li><li>- [ ] Tomate $ 2.500 COL</li> <li>- [ ] Cebolla $ 2.500 COL </li> <li> - [ ] lechuga $ 2.500 COL </li><li>- [ ] Papas Francesas $ 2.500 COL </li> <li> - [ ] Maíz $ 2.500 COL </li> <li> - [x] Tocineta $ 2.500 COL </li> <li> - [ ] Chorizo $ 2.500 COL </li> </ul> Total Adiciones: $15.000 COL | Juan Manuel Bolivar Mojica | Meseros |
| RQ-2.8 | | | | 
| RQ-2.9| El sistema mostrará los productos seleccionados, con la modificaciones hechas por el mesero(agregar o borrar) y se mostrará el resumen de la venta y el precio de dicho producto.Ejemplo: combo Sencillo<br>Eliminación ( - )<br><ul> <li> - [x] Tomate</li> <li> - [x] Lechuga </li> </ul> Adiciones( + )<ul> <li> - [x] Tocineta </li> </ul>Precio Total: $15.000 COL |Nicolas Cruz | Sistema | 
## 3. Gestión de Inventario
| Código | Descripción | Rol | Usuario Funcional |
| - | - | - | - |
| RQ-3.1 | Los meseros pueden consultar la disponibilidad de productos en el inventario. Si un producto tiene poco stock o está agotado, el sistema generará una notificación para el administrador. | Nicolas Cruz| Mesero |
|RQ-3.2 |El administrador es el único que puede añadir productos al inventario, definiendo su cantidad inicial sea en gramos o en unidades(el administrador deberá escoger y poner la cantidad necesaria), especificando nombre del producto y si el producto es alimenticio o no alimenticio. | Juan Manuel Bolivar Mojica | Administrador |
| RQ-3.3 | El administrador puede eliminar productos que ya no sean necesarios en el inventario, como productos alimenticios o no alimenticios. | Nicolas Cruz| Administrador |
| RQ-3.4 | Cuando la cantidad de un producto sea baja, el sistema notificará a los administradores para que tomen medidas antes de que se agote. | Juan Manuel Bolivar Mojica| Sistema |
| RQ-3.5 | Cuando un producto del inventario se haya agotado, el sistema debe generar una alerta urgente y notificar en el menú si algún producto depende de ese ingrediente para su preparación.  | Nicolas Cruz| Sistema |

## 4. Gestión de Facturación
| Código | Descripción | Rol | Usuario Funcional |
| - | - | - | - |
| RQ-4.1 |La aplicación debe generar una consulta para visualizar el registro de ventas totales de un dia (seleccionar la fecha de consulta), detallando los productos vendidos, sus precios, ingredientes agregados o eliminados   y cantidad de ingredientes gastados del inventario:Ejemplo Hamburguesa<br>Eliminación ( - )<br><ul> <li> - [x] Tomate</li> <li> - [x] Lechuga </li> </ul> Adiciones( + )<ul> <li> - [x] Tocineta </li> </ul><br>Precio Adiciones: $15.000 COL| Nicolas Cruz| Mesero |
| RQ-4.2 | Al procesar una orden, el sistema debe descontar automáticamente los ingredientes utilizados del inventario. | Nicolas Cruz| Sistema |

