# Daily Standups

## Daily 1. Fecha: 21-03-2025 3:30 pm

**Asistentes:**  
- [ ] _Juan Manuel Bolívar Mojica_ - Scrum Master  
- ✅ _Nicolás Cruz_ - Product Owner  


| HU     | Desarrollador             | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
|--------|--------------------------|------------|------------|--------------------|
| [HU-001](historia1)  | Nicolás Cruz  | Se inicio la base de datos pero aun esta creado en memoria  | Modificaciones en el código para la creación de nuevos registros  | Pasar la base de datos a una con persistencia, se usara postgres |
| [HU-002](historia2)  | Nicolás Cruz  | Se hizo modificación para que el usuario quede guardado en la base, se crean las distintas acciones al usuario  | se agrega la información a la base de datos   | Pasar base de datos a una con persistencia para mejorar registros |


---

## Daily 2. Fecha: 26-03-2025 6:00 pm

**Asistentes:**  
- [ ] _Juan Manuel Bolívar Mojica_ - Scrum Master  
- ✅ _Nicolás Cruz_ - Product Owner  
 

| HU     | Desarrollador             | ¿Qué hice? | ¿Qué hago? | ¿Qué voy a hacer? |
|--------|--------------------------|------------|------------|--------------------|
| [HU-027](historia27)  | Juan Manuel Bolívar Mojica | Implementacion de dependencia thyleaf para usar html en el fronted, implementacion tabla de los usuario mostrando id, nombre, apellido,cedula,  nombre usuario y rol | se agregaron modificaciones en el Entity usuario anadiendo nombre a las colomnas y una nueva colomna llamada rol | Se crear un nuevo controlador para poder usar las dependencia de thyleaf y mostrar la lista de usuario existente en la Postgress |
| [HU-003](historia3)  | Juan Manuel Bolívar Mojica | - | - | - |
| [HU-0015](historia15)  | Juan Manuel Bolívar Mojica | - | - | - |

# Daily Standups

## Daily 3. Fecha: 28-03-2025 3:00 pm

**Asistentes:**  
- [ ] _Juan Manuel Bolívar Mojica_ - Scrum Master  
- ✅ _Nicolás Cruz_ - Product Owner  

| HU     | Desarrollador   | ¿Qué hice?                              | ¿Qué hago?                                | ¿Qué voy a hacer?                                  |
|--------|------------------|------------------------------------------|--------------------------------------------|----------------------------------------------------|
| [HU-009](https://github.com/nicksparck/ResyAPP/wiki/HU-009) | Nicolás Cruz | Se creó la clase `ItemMenu` y estructura básica del menú | Se implementan funciones para modificar y guardar el menú | Conectar con el inventario para manejar stock automáticamente |

---

## Daily 4. Fecha: 01-04-2025 11:00 am

**Asistentes:**  
- [ ] _Juan Manuel Bolívar Mojica_ - Scrum Master  
- ✅ _Nicolás Cruz_ - Product Owner  

| HU     | Desarrollador   | ¿Qué hice?                          | ¿Qué hago?                            | ¿Qué voy a hacer?                                |
|--------|------------------|--------------------------------------|----------------------------------------|--------------------------------------------------|
| [HU-010](https://github.com/nicksparck/ResyAPP/wiki/HU-010) | Nicolás Cruz | Se creó el sistema de inventario con clase `Ingrediente` y `InventarioManager` | Se conectan ingredientes con productos del menú | Se prepara la lógica para descontar ingredientes en pedidos |

---

## Daily 5. Fecha: 09-04-2025 5:00 pm

**Asistentes:**  
- [ ] _Juan Manuel Bolívar Mojica_ - Scrum Master  
- ✅ _Nicolás Cruz_ - Product Owner  

| HU     | Desarrollador   | ¿Qué hice?                            | ¿Qué hago?                              | ¿Qué voy a hacer?                                |
|--------|------------------|----------------------------------------|------------------------------------------|--------------------------------------------------|
| [HU-011](https://github.com/nicksparck/ResyAPP/wiki/HU-011) | Nicolás Cruz | Se creó `Pedido`, `Factura`, y `FacturacionService` | Se calcula el total del pedido y se descuenta inventario | Se plantea persistencia con base de datos para guardar facturas |

---

# Sprint 1 - Historias de Usuario

| Código  | HU                                   | PHU | Sprint 1 |
|---------|--------------------------------------|-----|----------|
| <a name="hu001"></a>HU001 | Registro del Primer Administrador | L   | ✅ |
| <a name="hu002"></a>HU002 | Registro de Otros Usuarios       | M   | ✅ |
| <a name="hu003"></a>HU003 | Inicio de Sesión                 | S   | ✅ |
| <a name="hu015"></a>HU-015 | Validación de Usuario Existente  | S   | ✅ |
| <a name="hu009"></a>HU-009 | Crear y gestionar productos del menú        | M   | ✅ |
| <a name="hu010"></a>HU-010 | Gestionar ingredientes del inventario       | M   | ✅ |
| <a name="hu011"></a>HU-011 | Crear sistema de facturación y pedidos      | L   | ✅ |


---


