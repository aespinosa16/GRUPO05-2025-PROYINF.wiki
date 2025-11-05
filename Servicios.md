# Wiki: Página "Servicios"

Esta página documenta los *endpoints* de la API (la "interfaz" del Backend) que el Frontend utilizará para operar, basándose en el escenario de prototipo.

## 1. Autenticación de Usuario (Login)

Endpoint utilizado para verificar las credenciales de un usuario **existente** y permitir el acceso al sistema.

* **Endpoint:** `POST /api/auth/login`
* **Descripción:** Recibe las credenciales del usuario. Si son válidas, devuelve un *token* de sesión.
* **Solicitud (Request):** El Frontend debe enviar un JSON con el email y la contraseña.
* **Ejemplo de Request (JSON):**
    ```json
    {
      "email": "cliente.existente@ejemplo.com",
      "contrasena": "clave123"
    }
    ```
* **Respuesta Exitosa (Response 200 OK):** El Backend devuelve un token (para guardar la sesión) y los datos del usuario.
* **Ejemplo de Respuesta Exitosa (JSON):**
    ```json
    {
      "mensaje": "Inicio de sesión exitoso",
      "token": "eyJhbGciOiOjUzI1NiIsInR5cCI6IkpXVCJ9...",
      "usuario": {
        "nombre": "Eduardo Canales",
        "email": "cliente.existente@ejemplo.com"
      }
    }
    ```
* **Respuesta de Error (Response 401 Unauthorized):** Las credenciales son incorrectas.
* **Ejemplo de Respuesta de Error (JSON):**
    ```json
    {
      "error": "Credenciales inválidas. Por favor, intente nuevamente."
    }
    ```

---

## 2. Registro de Usuario (Register)

Endpoint utilizado para crear un usuario **nuevo** en el sistema. (¡Este es el que dijo tu compañero!).

* **Endpoint:** `POST /api/auth/register`
* **Descripción:** Recibe los datos para crear una cuenta nueva.
* **Solicitud (Request):** El Frontend debe enviar un JSON con el email, contraseña y el número de teléfono.
* **Ejemplo de Request (JSON):**
    ```json
    {
      "email": "usuario.nuevo@ejemplo.com",
      "contrasena": "miClavesoloyolose2",
      "numero": "+56987654321"
    }
    ```
* **Respuesta Exitosa (Response 201 Created):** El Backend confirma que el usuario fue creado.
* **Ejemplo de Respuesta Exitosa (JSON):**
    ```json
    {
      "mensaje": "Usuario registrado con éxito. Por favor, inicie sesión."
    }
    ```
* **Respuesta de Error (Response 400 Bad Request):** El correo ya está en uso.
* **Ejemplo de Respuesta de Error (JSON):**
    ```json
    {
      "error": "El correo 'usuario.nuevo@ejemplo.com' ya está en uso."
    }
    ```

---

## 3. Solicitud de Préstamo (HU2)

Endpoint principal para la creación de una nueva solicitud de préstamo, correspondiente al flujo de la Historia de Usuario 2.

* **Endpoint:** `POST /api/solicitudes`
* **Descripción:** Recibe los datos personales y de ingresos del formulario de solicitud. Valida los datos y crea un nuevo registro en el sistema.
* **Solicitud (Request):** El Frontend debe enviar un JSON con todos los datos recolectados en el formulario de la HU2.
* **Ejemplo de Request (JSON):**
    ```json
    {
      "rut": "12.345.678-9",
      "nombreCompleto": "Eduardo Canales",
      "email": "cliente.existente@ejemplo.com",
      "telefono": "+56987654321",
      "rentaLiquida": 850000,
      "antiguedadLaboral": 2,
      "montoSolicitado": 5000000,
      "plazoMeses": 36
    }
    ```
* **Respuesta Exitosa (Response 201 Created):** El Backend confirma que la solicitud fue recibida y creada, y devuelve el número de seguimiento (Criterio de Aceptación 3).
* **Ejemplo de Respuesta Exitosa (JSON):**
    ```json
    {
      "mensaje": "Solicitud de préstamo recibida con éxito.",
      "numeroSolicitud": "S-12345"
    }
    ```
* **Respuesta de Error (Response 400 Bad Request):** Faltan datos obligatorios o el formato es incorrecto.
* **Ejemplo de Respuesta de Error (JSON):**
    ```json
    {
      "error": "Datos incompletos o inválidos. El campo 'rut' es obligatorio."
    }
    ```