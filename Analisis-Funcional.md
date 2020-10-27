Esta fase de analisis indica QUE hace el sistema y sus limitaciones.

# Requisitos Funcionales
## Reunimos las funciones de la Aplicación:
> - RF1: Creación, identificación y modificación de usuarios
> - RF2: Camarero/Cliente/Administración: Visualizar carta
### Administración
> - RF3: Creación de Carta del Restaurante
> - RF4: Modificación del precio de los platos-bebidas agregados a la carta
> - RF5: Gestión de Reservas
> - RF6: Visualización de Informes
> - RF7: Recibir y responder mensajes de los clientes
### Cocina
> - RF8: Visualización de Comandas
> - RF9: Notificación de platos a los camareros
### Camarero
> - RF10: Camarero: Realizar comandas
> - RF11: Camarero: Visualización de mesas y reservas
> - RF12: Camarero: Visualizar notificaciones de Cocina
### Cliente
> - RF13: Visualizar notificaciones
> - RF14: Agregar y Editar valoraciones de platos
> - RF15: Subida de fotos de platos
> - RF16: Visualización de mapa del restaurante
> - RF17: Realizar pedidos
> - RF18: Visualizar estado de los pedidos
> - RF19: Visualizar historial de visitas y pedidos
> - RF20: Visualizar, Editar y Agregar métodos de pago
> - RF21: Visualizar métodos de contacto con el restaurante
> - RF22: Enviar mensaje al responsable
# Requisitos no Funcionales
### Indicamos las restricciones del cliente a la aplicación que necesita:
- RNF1: Desarrollo de App Movil Cliente en Android e iOS con React Native
- RNF2: Sistema de Auth y DB con Firebase
- RNF3: Despliegue de Servidor en AWS de Amazon
- RNF4: El servidor debe ser una API Rest con Spring Boot

# Requisitos de información
### Representacion de entidades que manejaran las tareas:
* RI1: Usuario.
> - IDUsuario
> - Nombre y Apellidos
> - Password
> - Correo Electronico
* RI2: Metodos de Pago Tarjeta:
> - Numero Tarjeta
> - Nombre y Apellidos del usuario
> - Fecha de Caducidad
> - CVV
* RI3: Carta
> - Platos-bebidas
> - Precios
* RI4: Comandas
> - Numero Mesa
> - Platos-bebidas pedidos
> - Precio total
* RI5: Mensajes Responsable
> - Remitente
> - Mensaje
* RI6: Reserva
> - Nombre y Apellidos
> - TLF
> - Numero Mesa
> - Hora