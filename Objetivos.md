## Objetivo Principal

| El cliente necesita: | Para eso, el cliente solicita: |
|----------------------|--------------------------------|
| Combatir el avance de la competencia, acrecentar la rentabilidad y recuperar la participación de mercado manteniendo la asequibilidad del crédito de consumo. | Digitalización al 100% del servicio de crédito de consumo para personas naturales, con un sistema centrado en la experiencia de ususario y la escalabilidad. |

---

## Objetivos Generales
1. Se necesita definir parámetros de método Scoring.
2. Se debe implementar una base de datos.

---

## Objetivos Clave

| Se quiere implementar: | Para eso, se necesita adicionalmente: |
|----------------------|--------------------------------|
| Campañas (e-mail marketing) de pre-aprobaciones de créditos para clientes potenciales con modelo Scoring. | - Recopilación de antecedentes financieros y datos personales de POTENCIALES clientes.<br> - Filtro de registros aptos para pre-aprobaciones. |
| Simulador de crédito simple de usar, visualmente atractivo, que entregue información detallada. |    |
| Armado de solicitud de crédito con validación de admisibilidad previo a envío. | - Aplicar reglas de admisibilidad definidas por la institución para validar/negar envío de solicitud. |
| Evaluación de riesgo con modelo Scoring para aceptar/rechazar solicitud de crédito. | - Aplicar modelo Scoring.<br> - Aplicar reglas de evaluación de riesgo para aceptar/rechazar solicitud. |
| Firma virtual de documentos. | - Implementar tecnología de biometría facial para autenticar cara.<br> - Implementar tecnología OCR para documentos físicos de forma digital.<br> - Implementación de firma digital avanzada (dígase, clave única).|
| Activación de crédito de consumo. | - Implementación y almacenamiento de instancia de "operación de préstamo".<br> - Almacenamiento de evidencia de validez de la operación. |
| Sub-sistema de desembolso universal (para cualquier banco) disponible 24x7. |    |
| Automatización de notificación de cobranza de cuotas para cualquier canal digital. |    |
| Vinculación con portales de pago para pagar cuotas de forma rápida y segura. |    |

## Criterios de Éxito

1. **Dada** una persona natural cuyos datos cumplen con los requisitos de admisibilidad, **cuando** llena todos los campos de datos requeridos, **entonces** se le permite enviar su solicitud.

2. **Dada** una persona natural cuyos datos NO cumplen con los requisitos de admisibilidad, **cuando** llena todos los campos de datos requeridos, **entonces** NO se le permite enviar su solicitud.

3. **Dada** una persona natural cuyo Score es suficiente para aprobar la evaluación de riesgo, **cuando** se evalúe su solicitud, **entonces** se le aprobará el crédito de consumo.

4. **Dada** una persona natural cuyo Score NO es suficiente para aprobar la evaluación de riesgo, **cuando** se evalúe su solicitud, **entonces** se le rechazará el crédito de consumo.

5. **Dada** una persona natural con crédito aprobado, **cuando** se autentiquen todos sus documentos, **entonces** se activará el crédito de consumo y se almacenará evidencia de la operación en la base de datos.



