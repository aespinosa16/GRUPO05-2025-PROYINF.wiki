# Wiki: Página "Servicios"

Esta página documenta los *endpoints* de la API que el Frontend utilizará para operar, basándose en el escenario de prototipo.

## 1. Autenticación de Usuario (Login)

Endpoint utilizado para verificar las credenciales del usuario y permitir el acceso al sistema.

* **Endpoint:** `POST /api/auth/login`
* **Descripción:** Recibe las credenciales del usuario. Si son válidas, devuelve un *token* de sesión.
* **Solicitud (Request):** El Frontend debe enviar un JSON con el email y la contraseña. Ejemplo:

    ```json
    {
      "email": "cliente@ejemplo.com",
      "contrasena": "clave1234"
    }
    ```
* **Respuesta Exitosa (Response 200 OK):** El Backend devuelve un token (para guardar la sesión) y los datos del usuario.
    ```json
    {
      "mensaje": "Inicio de sesión exitoso",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "usuario": {
        "nombre": "Eduardo Canales",
        "email": "cliente@ejemplo.com"
      }
    }
    ```
* **Respuesta de Error (Response 401 Unauthorized):** Las credenciales son incorrectas.
    ```json
    {
      "error": "Credenciales inválidas. Por favor, intente nuevamente."
    }
    ```

---

## 2. Solicitud de Préstamo (HU2)

Endpoint principal para la creación de una nueva solicitud de préstamo, correspondiente al flujo de la Historia de Usuario 2.

* **Endpoint:** `POST /api/solicitudes`
* **Descripción:** Recibe los datos personales, de ingresos y (eventualmente) los documentos del formulario de solicitud. Valida los datos y crea un nuevo registro en el sistema.
* **Solicitud (Request):** El Frontend debe enviar un JSON con todos los datos recolectados en el formulario de la HU2. Ejemplo:

    ```json
    {
      "rut": "12.345.678-9",
      "nombreCompleto": "Eduardo Canales",
      "email": "cliente@ejemplo.com",
      "telefono": "+56912345678",
      "rentaLiquida": 850000,
      "antiguedadLaboral": 2,
      "montoSolicitado": 5000000,
      "plazoMeses": 36
    }
    ```
    *(Nota: La carga de archivos (documentos) se manejará probablemente en un endpoint separado, pero por ahora, esto cubre el formulario principal).*

* **Respuesta Exitosa (Response 201 Created):** El Backend confirma que la solicitud fue recibida y creada, y devuelve el número de seguimiento (Criterio de Aceptación 3).
    ```json
    {
      "mensaje": "Solicitud de préstamo recibida con éxito.",