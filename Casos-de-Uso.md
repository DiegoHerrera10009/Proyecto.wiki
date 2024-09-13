# Casos de Uso del Software para Cajero Automático

## Caso de Uso 1: Autenticación del Usuario
- **Descripción**: El usuario debe autenticarse mediante su tarjeta bancaria y PIN antes de realizar cualquier operación en el cajero automático.
- **Actor**: Usuario
- **Precondición**: El usuario tiene una tarjeta bancaria activa.
- **Flujo Básico**:
  1. El usuario inserta la tarjeta en el cajero automático.
  2. El sistema solicita el PIN.
  3. El usuario ingresa el PIN.
  4. El sistema valida el PIN con los datos del banco.
  5. Si el PIN es correcto, el sistema permite el acceso a las funciones del cajero.
- **Resultado Esperado**: El usuario accede al sistema y puede realizar operaciones.

---

## Caso de Uso 2: Consulta de Saldo
- **Descripción**: El usuario puede consultar el saldo de una o más cuentas asociadas a su tarjeta bancaria.
- **Actor**: Usuario
- **Precondición**: El usuario está autenticado.
- **Flujo Básico**:
  1. El usuario selecciona la opción "Consultar saldo".
  2. El sistema muestra las cuentas disponibles del usuario.
  3. El usuario selecciona la cuenta.
  4. El sistema muestra el saldo actual de la cuenta seleccionada.
- **Resultado Esperado**: El saldo de la cuenta es mostrado al usuario.

---

## Caso de Uso 3: Retiro de Efectivo
- **Descripción**: El usuario retira una cantidad de efectivo de su cuenta bancaria.
- **Actor**: Usuario
- **Precondición**: El usuario está autenticado y tiene saldo suficiente en su cuenta.
- **Flujo Básico**:
  1. El usuario selecciona la opción "Retiro de efectivo".
  2. El sistema muestra las cuentas disponibles y el saldo de cada una.
  3. El usuario selecciona la cuenta y el monto a retirar.
  4. El sistema valida si el cajero tiene suficiente efectivo disponible.
  5. Si el cajero tiene suficiente efectivo, el sistema entrega el dinero.
  6. El sistema registra la transacción.
- **Resultado Esperado**: El usuario recibe el efectivo solicitado y la transacción es registrada.

---

## Caso de Uso 4: Depósito de Efectivo
- **Descripción**: El usuario deposita una cantidad de efectivo en su cuenta bancaria.
- **Actor**: Usuario
- **Precondición**: El usuario está autenticado.
- **Flujo Básico**:
  1. El usuario selecciona la opción "Depósito".
  2. El sistema muestra las cuentas disponibles.
  3. El usuario selecciona la cuenta para el depósito.
  4. El usuario introduce el dinero en el cajero.
  5. El sistema cuenta el dinero y lo registra en la cuenta seleccionada.
  6. El sistema registra la transacción.
- **Resultado Esperado**: El dinero es depositado y reflejado en la cuenta del usuario.

---

## Caso de Uso 5: Transferencia de Dinero
- **Descripción**: El usuario transfiere fondos entre sus cuentas o a otras cuentas en el banco.
- **Actor**: Usuario
- **Precondición**: El usuario está autenticado.
- **Flujo Básico**:
  1. El usuario selecciona la opción "Transferencia".
  2. El sistema solicita la cuenta de origen y la cuenta destino.
  3. El usuario introduce el monto a transferir.
  4. El sistema valida la cuenta destino.
  5. El sistema procesa la transferencia y actualiza los saldos.
  6. El sistema registra la transacción.
- **Resultado Esperado**: El dinero es transferido correctamente entre las cuentas.

---

## Caso de Uso 6: Pago de Servicios
- **Descripción**: El usuario realiza el pago de servicios (como agua o electricidad) desde su cuenta bancaria.
- **Actor**: Usuario
- **Precondición**: El usuario está autenticado.
- **Flujo Básico**:
  1. El usuario selecciona la opción "Pago de servicios".
  2. El sistema muestra las opciones de servicios disponibles para el pago.
  3. El usuario selecciona el servicio a pagar e introduce el monto.
  4. El sistema valida y procesa el pago.
  5. El sistema registra la transacción.
- **Resultado Esperado**: El servicio es pagado y la transacción es registrada.

---

## Caso de Uso 7: Reabastecimiento de Efectivo
- **Descripción**: El sistema alerta y coordina el reabastecimiento de efectivo cuando el cajero se queda sin fondos.
- **Actor**: Sistema, Carro de Valores
- **Precondición**: El cajero automático tiene bajo nivel de efectivo.
- **Flujo Básico**:
  1. El sistema detecta que el nivel de efectivo del cajero es bajo.
  2. El sistema genera una alerta para el banco.
  3. El carro de valores llega al cajero para reabastecerlo.
  4. El sistema actualiza el estado del cajero una vez reabastecido.
  5. El sistema registra la transacción de reabastecimiento.
- **Resultado Esperado**: El cajero automático es reabastecido y el estado del efectivo es actualizado.

---

## Caso de Uso 8: Registro de Transacciones
- **Descripción**: El sistema debe registrar todas las transacciones realizadas por los usuarios.
- **Actor**: Sistema
- **Precondición**: El usuario realiza una transacción (retiro, consulta, etc.).
- **Flujo Básico**:
  1. El sistema registra la transacción realizada por el usuario.
  2. Los detalles de la transacción (tipo, monto, cuenta, fecha/hora) se almacenan en la base de datos.
- **Resultado Esperado**: Todas las transacciones son registradas correctamente en el sistema.

---

## Caso de Uso 9: Soporte Multilingüe
- **Descripción**: El sistema ofrece la opción de elegir entre diferentes idiomas para facilitar la usabilidad.
- **Actor**: Usuario
- **Precondición**: El usuario accede al sistema.
- **Flujo Básico**:
  1. El usuario selecciona el idioma preferido en la pantalla de bienvenida.
  2. El sistema cambia la interfaz al idioma seleccionado.
- **Resultado Esperado**: El usuario interactúa con el sistema en su idioma preferido.
