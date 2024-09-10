# Requerimientos del Software para Cajero Automático

## Requerimientos Funcionales

1. **Autenticación del Usuario**
   - El sistema debe permitir que los usuarios se autentiquen utilizando una tarjeta bancaria y un PIN.
   - El sistema debe validar el PIN con la información registrada en la base de datos del banco.

2. **Consulta de Saldo**
   - El sistema debe permitir que el usuario consulte el saldo de una o más cuentas vinculadas a su tarjeta bancaria.

3. **Retiros de Efectivo**
   - El sistema debe permitir al usuario realizar retiros de efectivo dentro de los límites permitidos por la cuenta.
   - El sistema debe verificar la disponibilidad de efectivo en el cajero automático antes de procesar el retiro.

4. **Depósitos**
   - El sistema debe permitir al usuario realizar depósitos a su cuenta bancaria, actualizando el saldo correspondiente.

5. **Transferencias**
   - El sistema debe permitir a los usuarios realizar transferencias entre sus cuentas o a cuentas de terceros en el mismo banco.

6. **Pago de Servicios**
   - El sistema debe permitir el pago de servicios (por ejemplo, agua, electricidad) mediante la cuenta bancaria del usuario.

7. **Reabastecimiento de Efectivo**
   - El sistema debe generar una alerta cuando el cajero automático tenga bajo nivel de efectivo.
   - El sistema debe registrar el reabastecimiento de efectivo realizado por el carro de valores, actualizando el estado del cajero.

8. **Registro de Transacciones**
   - El sistema debe registrar todas las transacciones realizadas por los usuarios, incluyendo tipo de transacción, monto, y fecha/hora.

9. **Soporte Multilingüe**
   - El sistema debe permitir a los usuarios seleccionar el idioma de la interfaz (ej. inglés y español).

10. **Seguridad en las Transacciones**
    - El sistema debe encriptar todas las transacciones y los datos sensibles del usuario, como el PIN.

## Requerimientos No Funcionales

1. **Disponibilidad**
   - El sistema debe estar disponible 24/7 para los usuarios, con un tiempo de inactividad mínimo.
   - En caso de fallos técnicos, el sistema debe ser capaz de recuperarse automáticamente o notificar al personal de mantenimiento.

2. **Rendimiento**
   - El sistema debe procesar cada transacción en un tiempo máximo de 2 segundos.
   - El cajero automático debe ser capaz de gestionar hasta 100 transacciones por hora sin perder rendimiento.

3. **Seguridad**
   - Toda la comunicación entre el cajero automático y el banco debe estar cifrada utilizando estándares como SSL/TLS.
   - Los datos personales de los usuarios deben ser protegidos en todo momento para evitar accesos no autorizados.

4. **Escalabilidad**
   - El sistema debe ser capaz de agregar nuevos cajeros automáticos y expandir la infraestructura bancaria sin interrumpir el servicio actual.

5. **Usabilidad**
   - La interfaz debe ser intuitiva y fácil de usar para usuarios de cualquier edad y conocimiento técnico.
   - El sistema debe ofrecer asistencia auditiva para usuarios con discapacidades visuales.

6. **Mantenimiento**
   - El sistema debe permitir actualizaciones de software sin interrumpir el servicio de los cajeros automáticos.
   - El sistema debe ser capaz de detectar y reportar automáticamente fallos o errores de hardware.

## Requerimientos del Carro de Valores

1. **Registro de Reabastecimiento**
   - El sistema debe registrar automáticamente cada visita del carro de valores, incluyendo la cantidad de efectivo entregado y la fecha/hora del reabastecimiento.

2. **Notificaciones Automáticas**
   - El sistema debe notificar automáticamente al banco cuando el nivel de efectivo en el cajero sea bajo, activando una solicitud para el carro de valores.
