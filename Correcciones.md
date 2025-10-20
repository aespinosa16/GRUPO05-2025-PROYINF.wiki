En esta entrada se mantiene registro de cada cambio realizado para satisfacer las observaciones hechas por el equipo de revisión.
Dichos cambios registrados son, exclusivamente, aquellos que se mencionen como requeridos en el feedback recibido tras la entrega de cada hito.

## Correcciones post Hito 1

### Documentación:

+ Se crea tag "hito-1".

### Wiki - Actores Relevantes:

+ Se agrega el actor faltante "Comunicación", que estaba únicamente incluido en el Diagrama de Contexto.  
+ Se cambian los nombres de los actores para que compartan nombre con sus homólogos en el Diagrama de Contexto.

### Wiki - Modelo de Dominio:

+ Se corrige la relación entre "Contrato" y "Préstamo", ahora es 1..1.
+ "Reglas" ahora es un atributo de "EvaluaciónRiesgo" y deja de ser una entidad propia.
+ "Scoring" ya no es una entidad.
+ Se eliminaron 6 entidades: "Simulacion", "ValidacionIdentidad", "BancoExterno", "Desembolso", "ReporteExterno", "Documento". Principalmente para un mayor flujo a la hora de entender nuestro Modelo y ser más precisos.