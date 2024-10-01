[FORMATO PLAN DE PRUEBAS.docx](https://github.com/user-attachments/files/17216894/FORMATO.PLAN.DE.PRUEBAS.docx)

# Plan de Pruebas: Software para Cajero Automático

## CASO DE PRUEBA PARA LA HISTORIA DE USUARIO: RF1 - Autenticación del Usuario

### Información General
| Aplicación de Software | Tester             | Versión de lanzamiento | Fecha           |
|------------------------|--------------------|------------------------|-----------------|
| Software para Cajero Automático | [Nombre del Tester] | 1.0                    | [Fecha de ejecución] |

---

### Información de Prueba
| Caso de uso                                | Pre-requisitos                                                                 |
|--------------------------------------------|---------------------------------------------------------------------------------|
| Autenticación del usuario con tarjeta bancaria y PIN | 1. El usuario debe tener una tarjeta bancaria activa.<br>2. El sistema debe tener acceso a la base de datos bancaria para validar el PIN. |
| Código                                     | Dependencias                                                                   |
| RF1                                        | Base de datos bancaria.                                                        |

---

### Escenarios de Pruebas

#### Escenario No.1
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario se autentica exitosamente usando una tarjeta válida y el PIN correcto. | El usuario debe tener una tarjeta bancaria válida y un PIN registrado en el sistema. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar el PIN.<br>3. Confirmar la autenticación. | El sistema autentica al usuario y muestra el menú principal.                    |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | [Ninguna / Detalles adicionales]   |

---

#### Escenario No.2
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario intenta autenticarse con un PIN incorrecto.       | El usuario tiene una tarjeta bancaria válida pero ingresa un PIN incorrecto.    |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar un PIN incorrecto.<br>3. Confirmar la autenticación. | El sistema rechaza el intento y solicita reingresar el PIN.                    |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | [Detalles adicionales si aplica]   |

---

#### Escenario No.3
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario excede el número de intentos fallidos de autenticación. | El usuario tiene una tarjeta bancaria válida, pero ingresa el PIN incorrecto tres veces. |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar un PIN incorrecto tres veces.<br>3. Intentar autenticarse nuevamente. | El sistema bloquea la cuenta temporalmente y emite una alerta.                 |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | [Detalles adicionales si aplica]   |

---

#### Escenario No.4
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El usuario autentica con una tarjeta vencida.                | El usuario tiene una tarjeta bancaria vencida.                                  |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria vencida.<br>2. Intentar autenticarse. | El sistema rechaza la autenticación e informa que la tarjeta ha expirado.      |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | [Detalles adicionales si aplica]   |

---

#### Escenario No.5
| Descripción                                                 | Precondiciones                                                                 |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| El sistema tiene una falla en la conexión con la base de datos durante la autenticación. | El sistema no puede acceder a la base de datos bancaria.                       |

| Pasos de la prueba                                           | Resultado esperado                                                             |
|-------------------------------------------------------------|--------------------------------------------------------------------------------|
| 1. Insertar la tarjeta bancaria.<br>2. Ingresar el PIN.<br>3. Intentar autenticarse. | El sistema muestra un error de conexión y solicita al usuario intentarlo más tarde. |

| Resultado obtenido                                           | Calificación        | Observaciones                      |
|-------------------------------------------------------------|---------------------|-------------------------------------|
| [Resultado de la prueba]                                     | [Aprobado/No Aprobado] | [Detalles adicionales si aplica]   |




