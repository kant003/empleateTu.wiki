

**Historias de Usuario y Tareas**

A continuación, se presentan las historias de usuario para el proyecto, divididas en tareas, priorizadas y con asignación de puntos de historia. Las prioridades se clasifican como **Alta**, **Media** o **Baja**, y los puntos de historia se asignan en base a la complejidad y el esfuerzo estimado (usando la escala de Fibonacci: 1, 2, 3, 5, 8, 13).

Tipos de usuario:
- **usuario no logueado**: no ha iniciado sessión
- **usuario administrador**: puede administrar usuario y ofertas de trabajo
- **usuario registrado**: se ha registrado y solo puede ver la pagina home
- **usuario vip**: el administrador le ha dado acceso especial, y podrá ver ofertas de trabajo.
---



### **#UH0 home:**

**Como usuario no logueado, quiero poder ver la página home para informarme sobre la web y otener publicidad del centro de formación.**

- **Prioridad**: Alta
- **Puntos de Historia**: 2

**Tareas:**

1. Diseñar pagina statica del home. *(2)*




### **#UH1 registro usuario:**

**Como usuario no logueado, quiero registrarme para poder acceder a las ofertas de trabajo.**

- **Prioridad**: Alta
- **Puntos de Historia**: 5

**Tareas:**

1. Diseñar el formulario de registro. *(2)*
2. Implementar validación de datos en el formulario. *(2)*
3. Desarrollar la lógica de registro en el back-end. *(3)*
4. Encriptar y almacenar contraseñas de forma segura. *(3)*
5. Crear confirmación de registro (email de verificación). (opcional) *(3)*
6. Realizar pruebas unitarias e integrales del proceso de registro. *(2)*




---

### **#UH2 iniciar sesión / login:**

**Como usuario no logueado, quiero iniciar sesión para acceder a la web.**

- **Prioridad**: Alta
- **Puntos de Historia**: 3

**Tareas:**

1. Diseñar el formulario de inicio de sesión. *(1)*
2. Implementar autenticación de usuario en el back-end. *(2)*
3. Gestionar sesiones o cookies para mantener la sesión activa. *(2)*
5. Pruebas unitarias e integrales del inicio de sesión. *(1)*



---

### **#UH2A Iniciar Sessión con Google:**

**Como usuario no logueado, quiero iniciar sesión usando Google para acceder a la web.**

- **Prioridad**: Media
- **Puntos de Historia**: 3

**Tareas:**

1. Integrar autenticación con proveedores como Google, Github, Facebook... *(3)*
2. Gestionar permisos y datos obtenidos de las redes sociales. *(2)*
3. Pruebas unitarias e integrales del inicio de sesión social. *(2)*


---

### **#UH3 recuperar contraseña:**

**Como usuario registrado, quiero recuperar mi contraseña en caso de olvidarla.**

- **Prioridad**: Baja
- **Puntos de Historia**: 5

**Tareas:**

1. Crear página/formulario para solicitar recuperación de contraseña. *(1)*
2. Implementar envío de correo electrónico con enlace de restablecimiento. *(3)*
3. Diseñar página para establecer nueva contraseña. *(1)*
4. Validar tokens de restablecimiento y actualizar contraseña en el sistema. *(3)*
5. Pruebas unitarias e integrales del proceso de recuperación. *(2)*



---




### **#UH4 editar usuario:**

**Como usuario administrador, quiero poder editar el perfil de un usuario registrado para mantener la información actualizada.**

- **Prioridad**: Media
- **Puntos de Historia**: 5

**Tareas:**

1. Diseñar la página de perfil de usuario. *(2)*
2. Implementar funcionalidad para editar información personal. Podrá modificar campos como rol o active *(2)*
3. Validar y actualizar cambios en el back-end. *(2)*
4. Añadir opción para subir foto de perfil (opcional). *(3)*
5. Pruebas unitarias e integrales de la gestión del perfil. *(2)*


---

### **#UH4A editar mi usuario:**

**Como usuario registrado, quiero poder editar mi perfil para mantener mis datos actualizados.**

- **Prioridad**: Media
- **Puntos de Historia**: 5

**Tareas:**

1. Diseñar la página de perfil de usuario. *(2)*
2. Implementar funcionalidad para editar información personal. No podrá modificar campos como rol, active. Si podrá modificar campos como recibir ofertas email*(2)*
3. Validar y actualizar cambios en el back-end. *(2)*
4. Añadir opción para subir foto de perfil (opcional). *(3)*
5. Pruebas unitarias e integrales de la gestión del perfil. *(2)*


---

### **#UH5 listar usuarios:**

**Como administrador, quiero listar usuarios registrados para gestionarlos.**

- **Prioridad**: Alta
- **Puntos de Historia**: 8

**Tareas:**

1. Listar usuarios registrados con detalles básicos. *(2)*
2. Obtener los datos en el back-end. *(2)*
3. Pruebas unitarias e integrales de gestión de usuarios. *(2)*


---


### **#UH5A Filtrar lista usuarios**

**Como administrador, quiero poder filtrar la lista de usuarios registrados para gestionarlos más fácilmente.**

- **Prioridad**: Alta
- **Puntos de Historia**: 8

**Dependencia**
Depende de la historia de usuario UH5

**Tareas:**

1. Añadir filtros por rol. *(2)*
2. Obtener los datos en el back-end. *(2)*
3. Pruebas unitarias e integrales de gestión de usuarios. *(2)*


---


### **#UH6 ver un usuario:**

**Como usuario, quiero ver los datos de un usuario registrado, solo si soy un administrador o el usuario soy yo.**

- **Prioridad**: Media
- **Puntos de Historia**: 8

**Tareas:**

2. Página con información de usuario. *(3)*
3. Obtener los datos en el back-end. *(3)*
4. Pruebas unitarias e integrales de notificaciones. *(2)*

---


### **#UH7 lista de ofertas:**

**Como usuario vip o administrador, quiero listar ofertas para ver las ofertas publicadas.**

- **Prioridad**: Alta
- **Puntos de Historia**: 8

**Tareas:**

1. Diseñar el listado de ofertas de trabajo. *(2)*
4. Optimizar consultas a la base de datos para rendimiento en el back-end. *(3)*
5. Pruebas unitarias e integrales de búsqueda y filtrado. *(2)*

---



### **#UH7A Buscar ofertas:**

**Como usuario, quiero buscar ofertas para encontrar las que me interesan.**

- **Prioridad**: Alta
- **Puntos de Historia**: 8

**Dependencia**
Depende de la historia de usuario UH7

**Tareas:**

2. Implementar funcionalidad de búsqueda por palabras clave. *(3)*
4. Optimizar consultas a la base de datos para rendimiento. *(3)*
5. Pruebas unitarias e integrales de búsqueda y filtrado. *(2)*

---


### **#UH7B filtrar ofertas:**

**Como usuario, quiero filtrar ofertas para encontrar las que me interesan.**

- **Prioridad**: Media
- **Puntos de Historia**: 8

**Dependencia**
Depende de la historia de usuario UH7

**Tareas:**

3. Añadir filtros por ubicación, industria, tipo de trabajo, etc. *(3)*
4. Optimizar consultas a la base de datos para rendimiento en el back-end. *(3)*
5. Pruebas unitarias e integrales de búsqueda y filtrado. *(2)*

---



### **#UH8 detalle de oferta:**

**Como usuario registrado, quiero ver detalles de una oferta para obtener más información.**

- **Prioridad**: Alta
- **Puntos de Historia**: 3

**Tareas:**

1. Diseñar la página de detalles de la oferta. *(2)*
2. Implementar carga de datos específicos de la oferta seleccionada. *(2)*
3. Añadir opción para volver al listado o aplicar (si se implementa). *(1)*
4. Pruebas unitarias e integrales de visualización de detalles. *(1)*


---



### **#UH8A calificar oferta:**

**Como usuario registrado, quiero poder calificar del 0 al 5 una oferta para ponerle una puntuación.**

- **Prioridad**: Baja
- **Puntos de Historia**: 3

**Tareas:**

1. Diseñar la funcionalidad de calificación *(2)*
3. Añadir la lógica en el backend. *(1)*
4. Pruebas unitarias e integrales de visualización de detalles. *(1)*



---

### **#UH9 añadir oferta:**

**Como administrador, quiero crear nuevas ofertas de trabajo para publicarlas en la plataforma.**

- **Prioridad**: Alta
- **Puntos de Historia**: 5

**Tareas:**

1. Diseñar el formulario de creación de ofertas. *(2)*
2. Implementar validación y guardado de datos en el back-end. *(3)*
3. Añadir campos para fechas de publicación y expiración. *(2)*
4. Pruebas unitarias e integrales de creación de ofertas. *(2)*



---

### **#UH10 editar oferta:**

**Como administrador, quiero editar y eliminar ofertas existentes para mantener el contenido actualizado.**

- **Prioridad**: Alta
- **Puntos de Historia**: 5

**Tareas:**

1. Listar ofertas existentes con opciones de editar y eliminar. *(2)*
2. Implementar funcionalidad para editar ofertas. *(2)*
3. Implementar eliminación de ofertas con confirmación. *(2)*
4. Pruebas unitarias e integrales de edición y eliminación. *(2)*


---




### **#UH11 Gestión de categorias:**

**Como administrador, quiero gestionar (listar, añadir, eliminar) categorías: **

- **Prioridad**: Alta
- **Puntos de Historia**: 5

**Tareas:**

1. Listar las categorías existentes. *(2)*
2. Añadir nuevas categorías. *(2)*
3. Borrar una categoría existente. *(2)*
4. Añadir funcionalidades en backend. *(2)*
5. Pruebas unitarias e integrales de edición y eliminación. *(2)*


---




### **#UH_12 Mostrar ofertas en dispositivo ESP32:**

**Como administrador, quiero mostrar las ultimas ofertas publicadas en dispositivos ESP32 en ubicaciones estratégicas para mostrar ofertas de trabajo.**

- **Prioridad**: Baja
- **Puntos de Historia**: 13

**Tareas:**

1. Desarrollar firmware para ESP32 con pantalla para mostrar ofertas. *(5)*
2. Implementar API para enviar datos de ofertas a los dispositivos. *(3)*
3. Configurar y desplegar dispositivos en ubicaciones deseadas. *(3)*
4. Pruebas de conectividad y funcionamiento en campo. *(5)*

---



### **UH_13 Recibir notificaiones:**

**Como usuario, quiero recibir notificaciones cuando se publique una oferta nueva que coincidan con mis intereses.**

- **Prioridad**: Baja
- **Puntos de Historia**: 8

**Tareas:**

1. Implementar sistema de preferencias de usuario para notificaciones. *(3)*
2. Desarrollar lógica para identificar ofertas relevantes. *(3)*
3. Configurar envío de notificaciones por email o en la plataforma. *(3)*
4. Pruebas unitarias e integrales de notificaciones. *(2)*

---
