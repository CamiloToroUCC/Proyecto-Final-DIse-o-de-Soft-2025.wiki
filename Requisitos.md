# 3. Requisitos

## 3.1 Requisitos Funcionales

### 3.1.1 Gestión de Habitaciones

- **RF1.1:** El sistema debe permitir al administrador agregar, editar y eliminar tipos de habitaciones (ej.: estándar, suite).  
- **RF1.2:** El sistema debe mostrar la disponibilidad de habitaciones en tiempo real según las fechas seleccionadas.  
- **RF1.3:** El sistema debe permitir al administrador definir precios por tipo de habitación y temporada.  
- **RF1.4:** El sistema debe evitar la eliminación de habitaciones con reservas activas.  
- **RF1.5:** Los administradores deben poder asignar la capacidad máxima a cada habitación (ej.: número máximo de personas).

### 3.1.2 Consulta de Disponibilidad

- **RF2.1:** Los clientes deben poder buscar habitaciones disponibles ingresando las fechas de entrada y salida.  
- **RF2.2:** Los clientes deben poder filtrar resultados por tipo de habitación, precio y comodidades (ej.: WiFi, TV).  
- **RF2.3:** El sistema debe mostrar un calendario interactivo con días disponibles y no disponibles.  
- **RF2.4:** Los clientes deben poder filtrar habitaciones por capacidad (ej.: 2 adultos + 2 niños).

### 3.1.3 Reservas

- **RF3.1:** Los clientes deben poder seleccionar una habitación disponible y completar una reserva proporcionando sus datos personales (nombre, correo, teléfono).  
- **RF3.2:** El sistema debe generar un código de reserva único y enviar una confirmación por correo electrónico.  
- **RF3.3:** Los clientes deben poder modificar o cancelar reservas según las políticas predefinidas.  
- **RF3.4:** Los clientes deben poder realizar reservas grupales (múltiples habitaciones en una sola transacción).

### 3.1.4 Pagos en Línea

- **RF4.1:** El sistema debe integrar pasarelas de pago (ej.: PayPal, tarjetas de crédito).  
- **RF4.2:** El sistema debe enviar un comprobante de pago por correo electrónico.

### 3.1.5 Check-In y Check-Out

- **RF5.1:** El personal del hotel debe poder registrar el check-in utilizando el código de reserva.  
- **RF5.2:** El sistema debe generar una factura automática al realizar el check-out.  
- **RF5.3:** El sistema debe enviar recordatorios automáticos por correo o SMS antes del check-in y del check-out.  
- **RF5.4:** Los clientes deben poder realizar el check-in online antes de su llegada.

### 3.1.6 Gestión de Usuarios

- **RF6.1:** Los clientes deben poder crear cuentas para consultar su historial de reservas.  
- **RF6.2:** El sistema debe permitir al personal del hotel acceder a un panel de administración para gestionar reservas y habitaciones.  
- **RF6.3:** El sistema debe permitir la asignación de roles diferenciados (ej.: recepcionista, administrador, cliente).

## 3.2 Requisitos No Funcionales

### 3.2.1 Seguridad

- **RNF1.1:** Los datos de pago deben cifrarse mediante protocolos SSL/TLS.  
- **RNF1.2:** El sistema debe cumplir con el RGPD para la protección de datos personales.  
- **RNF1.3:** Se debe implementar autenticación de dos factores para el personal administrativo.

### 3.2.2 Rendimiento

- **RNF2.1:** El sistema debe soportar hasta 1,000 reservas simultáneas sin degradación del rendimiento.  
- **RNF2.2:** El tiempo de respuesta para consultar disponibilidad debe ser ≤ 2 segundos.

### 3.2.3 Usabilidad

- **RNF3.1:** La interfaz debe ser responsive y compatible con dispositivos móviles.  
- **RNF3.2:** El proceso de reserva debe completarse en un máximo de 5 pasos.  
- **RNF3.3:** La interfaz debe cumplir con los estándares de accesibilidad WCAG 2.1 para usuarios con discapacidades.

### 3.2.4 Compatibilidad

- **RNF4.1:** El sistema debe funcionar en los navegadores Chrome, Firefox, Safari y Edge.  
- **RNF4.2:** Debe integrarse con sistemas de gestión hotelera existentes (ej.: PMS).

### 3.2.5 Escalabilidad

- **RNF5.1:** La arquitectura del sistema debe permitir agregar nuevos hoteles o sucursales sin afectar el rendimiento.

### 3.2.6 Legal y Normativo

- **RNF6.1:** El sistema debe generar términos y condiciones claros para reservas y cancelaciones.  
- **RNF6.2:** El sistema debe calcular y aplicar impuestos turísticos según la ubicación del hotel.

### 3.2.7 Backup y Recuperación

- **RNF7.1:** El sistema debe realizar copias de seguridad diarias y permitir la recuperación de datos en menos de 1 hora.

### 3.2.8 Reportes y Analytics

- **RNF8.1:** El sistema debe generar reportes mensuales de ocupación, ingresos y cancelaciones.

### 3.2.9 Soporte Multilingüe

- **RNF9.1:** El sistema debe ofrecer soporte en al menos dos idiomas (ej.: español e inglés).

-----------------------------------------------------------
# Tabla de Requisitos

| Categoría                 | Requisitos                                  | Cantidad |
|---------------------------|---------------------------------------------|----------|
| **Requisitos Funcionales**| Gestión de Habitaciones RF1.1 – RF1.5         | 5        |
|                           | Consulta de Disponibilidad RF2.1 – RF2.4       | 4        |
|                           | Reservas RF3.1 – RF3.4                        | 4        |
|                           | Pagos en Línea RF4.1 – RF4.2                   | 2        |
|                           | Check-In y Check-Out RF5.1 – RF5.4             | 4        |
|                           | Gestión de Usuarios RF6.1 – RF6.3              | 3        |
| **Total, Funcionales**    |                                             | **22**   |
| **Requisitos No Funcionales** | Seguridad RNF1.1 – RNF1.3                   | 3        |
|                           | Rendimiento RNF2.1 – RNF2.2                     | 2        |
|                           | Usabilidad RNF3.1 – RNF3.3                      | 3        |
|                           | Compatibilidad RNF4.1 – RNF4.2                  | 2        |
|                           | Escalabilidad RNF5.1                          | 1        |
|                           | Legal y Normativo RNF6.1 – RNF6.2               | 2        |
|                           | Backup y Recuperación RNF7.1                   | 1        |
|                           | Reportes y Analytics RNF8.1                    | 1        |
|                           | Soporte Multilingüe RNF9.1                     | 1        |
| **Total, No Funcionales** |                                             | **16**   |
| **Total, General**        |                                             | **38**   |
