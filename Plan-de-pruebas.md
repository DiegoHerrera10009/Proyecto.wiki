[FORMATO PLAN DE PRUEBAS.docx](https://github.com/user-attachments/files/17216894/FORMATO.PLAN.DE.PRUEBAS.docx)


# Crear un archivo README.md en formato Markdown para el plan de pruebas del cajero automático

# Contenido del archivo README.md
md_content = """
# Plan de Pruebas: Software para Cajero Automático

## CASO DE PRUEBA PARA LA HISTORIA DE USUARIO: RF1 - Autenticación del Usuario

### Información General
- **Aplicación de Software:** Software para Cajero Automático
- **Tester:** [Nombre del Tester]
- **Versión de lanzamiento:** 1.0
- **Fecha:** [Fecha de ejecución]

---

### Información de Prueba
- **Caso de uso:** Autenticación del usuario con tarjeta bancaria y PIN
- **Pre-requisitos:**
  1. El usuario debe tener una tarjeta bancaria activa.
  2. El sistema debe tener acceso a la base de datos bancaria para validar el PIN.
- **Código:** RF1
- **Dependencias:** Base de datos bancaria.

---

### Escenarios de Pruebas

#### Escenario No.1
- **Descripción:** El usuario se autentica exitosamente usando una tarjeta válida y el PIN correcto.
- **Precondiciones:** El usuario debe tener una tarjeta bancaria válida y un PIN registrado en el sistema.
- **Pasos de la prueba:**
  1. Insertar la tarjeta bancaria.
  2. Ingresar el PIN.
  3. Confirmar la autenticación.
- **Resultado esperado:** El sistema autentica al usuario y muestra el menú principal.
- **Resultado obtenido:** [Resultado de la prueba]
- **Calificación:** [Aprobado/No Aprobado]
- **Observaciones:** [Ninguna / Detalles adicionales]

---

#### Escenario No.2
- **Descripción:** El usuario intenta autenticarse con un PIN incorrecto.
- **Precondiciones:** El usuario tiene una tarjeta bancaria válida pero ingresa un PIN incorrecto.
- **Pasos de la prueba:**
  1. Insertar la tarjeta bancaria.
  2. Ingresar un PIN incorrecto.
  3. Confirmar la autenticación.
- **Resultado esperado:** El sistema rechaza el intento y solicita reingresar el PIN.
- **Resultado obtenido:** [Resultado de la prueba]
- **Calificación:** [Aprobado/No Aprobado]
- **Observaciones:** [Detalles adicionales si aplica]

---

#### Escenario No.3
- **Descripción:** El usuario excede el número de intentos fallidos de autenticación.
- **Precondiciones:** El usuario tiene una tarjeta bancaria válida, pero ingresa el PIN incorrecto tres veces.
- **Pasos de la prueba:**
  1. Insertar la tarjeta bancaria.
  2. Ingresar un PIN incorrecto tres veces.
  3. Intentar autenticarse nuevamente.
- **Resultado esperado:** El sistema bloquea la cuenta temporalmente y emite una alerta.
- **Resultado obtenido:** [Resultado de la prueba]
- **Calificación:** [Aprobado/No Aprobado]
- **Observaciones:** [Detalles adicionales si aplica]

---

#### Escenario No.4
- **Descripción:** El usuario autentica con una tarjeta vencida.
- **Precondiciones:** El usuario tiene una tarjeta bancaria vencida.
- **Pasos de la prueba:**
  1. Insertar la tarjeta bancaria vencida.
  2. Intentar autenticarse.
- **Resultado esperado:** El sistema rechaza la autenticación e informa que la tarjeta ha expirado.
- **Resultado obtenido:** [Resultado de la prueba]
- **Calificación:** [Aprobado/No Aprobado]
- **Observaciones:** [Detalles adicionales si aplica]

---

#### Escenario No.5
- **Descripción:** El sistema tiene una falla en la conexión con la base de datos durante la autenticación.
- **Precondiciones:** El sistema no puede acceder a la base de datos bancaria.
- **Pasos de la prueba:**
  1. Insertar la tarjeta bancaria.
  2. Ingresar el PIN.
  3. Intentar autenticarse.
- **Resultado esperado:** El sistema muestra un error de conexión y solicita al usuario intentarlo más tarde.
- **Resultado obtenido:** [Resultado de la prueba]
- **Calificación:** [Aprobado/No Aprobado]
- **Observaciones:** [Detalles adicionales si aplica]
"""

# Guardar el archivo como README.md
file_path_md = "/mnt/data/README.md"
with open(file_path_md, "w") as f:
    f.write(md_content)

file_path_md

