# Resultados Finales

## 1. Aspectos Trabajados
En este hito, el equipo logró consolidar un **Prototipo Funcional (MVP)** que permite realizar el flujo de cara al cliente. Los aspectos logrados son:

* **Sistema de Autenticación (HU6):** Se implementó el registro de usuarios (con validación de correo duplicado) y el inicio de sesión exitoso.
* **Simulador de Crédito (HU1):** El simulador es funcional, calculando dinámicamente la cuota mensual y el costo total según el monto y plazo ingresado.
* **Solicitud y Documentación (HU2):** Se crearon los formularios de datos personales y la interfaz de carga de documentos (Cédula y Liquidaciones).
* **Confirmación de Solicitud (HU5):** El sistema genera un ticket de solicitud exitosa (ej: #S-72054) al finalizar el flujo.

## 2. Matriz de Trazabilidad
A continuación se muestra el estado actual de las funcionalidades respecto a las Historias de Usuario.

| Funcionalidad Principal | HU01 (Simulación) | HU02 (Solicitud) | HU03 (Evaluación) | HU04 (Firma) | HU05 (Notificación) | HU06 (Login) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Simulador de Cuotas** | **X** | | | | | |
| **Formulario de Solicitud** | | **X** | | | | **X** |
| **Carga de Documentos** | | **X** | | | | |
| **Motor de Evaluación de Riesgo** | | | *(Pendiente)* | | | |
| **Módulo de Firma Digital** | | | | *(Pendiente)* | | |
| **Confirmación de Envío** | | | | | **X** | |
| **Autenticación de Usuarios** | | | | | | **X** |

> *Nota: Las funcionalidades marcadas como (Pendiente) están diseñadas pero su implementación lógica completa se realizará en la siguiente iteración, tal como se menciona en las conclusiones.*

## 3. Evaluación del Proyecto

### ¿Se cumplieron los objetivos planteados?
**Respuesta: PARCIALMENTE.**
Logramos desarrollar con éxito todo el **Frontend y el flujo de navegación del usuario** (Login -> Simulación -> Solicitud -> Confirmación). Sin embargo, el **backend lógico de evaluación automática (HU3)** y la integración de **Firma Digital (HU4)** quedaron pendientes de implementación final debido a la complejidad de la lógica de negocio y restricciones de tiempo.

### ¿Fue un éxito el proyecto?
**Respuesta: SÍ, como Prototipo (MVP).**
Consideramos que el proyecto es un éxito porque logramos entregar una herramienta visualmente funcional que permite al usuario completar una solicitud. Aunque la evaluación interna (Riesgo) aún no es automática, el sistema captura los datos necesarios para que, en una etapa futura, el banco pueda procesarlos. La base del software es sólida y extensible.

## 4. Factores que Influyeron en el Resultado
Basado en nuestra experiencia durante el desarrollo, identificamos los siguientes puntos clave que determinaron el resultado final:

* **Curva de Aprendizaje:** La implementación de la autenticación de usuarios y el manejo de carga de archivos (documentos adjuntos) consumió más tiempo del planificado, lo que obligó a desplazar el desarrollo del motor de evaluación (HU3).
* **Priorización del "Happy Path":** Se tomó la decisión estratégica de asegurar primero que el flujo principal funcionara correctamente de principio a fin (desde el registro hasta la confirmación). Esto implicó que las validaciones exhaustivas de errores y casos borde en los formularios se postergaran para una fase de optimización posterior.
* **Gestión del Alcance:** Para cumplir con la entrega de un producto visualmente completo, nos enfocamos en la experiencia de usuario (Frontend) y la captura de datos, dejando los procesos complejos de procesamiento interno (Backend de riesgo) para futuras iteraciones.