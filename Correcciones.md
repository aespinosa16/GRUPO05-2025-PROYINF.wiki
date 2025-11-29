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

## Correcciones post Hito 2

### Documentación:

+ Se cambia el formato en el nombre de historias de usuario (issues). Ahora siguen el formato: HUX - <<Título>>.

### Issues - HU3:

+ Se cambia el usuario en "HU3 – Evaluación de riesgo crediticio" de "Sistema evaluador" a "cliente que ha enviado su solicitud de préstamo".

### Wiki - Modelo de Dominio:

+ Se compacta el modelo de dominio hasta solo 13 entidades.
+ Se eliminaron 6 entidades: "Simulacion", "ValidacionIdentidad", "Desembolso", "BancoExterno", "ReporteExterno", "Documento". Principalmente para un mayor flujo a la hora de entender nuestro Modelo y ser más precisos.

## Correcciones post Hito 3

### Código:

+ Se implementa un archivo `.gitignore` para evitar subir accidentalmente el directorio `node_modules`.
+ Se crea el prototipo correspondiente a la HU2 (Solictud de Crédito).
+ Se profundiza en el aspecto funcional del prototipo para cumplir con funcionalidades básicas.

### Documentación:

+ Se graba un video explicativo donde se habla más en profundidad sobre los cumplimientos de las HUs y se mencionan funcionalidades que faltan por implementar.

## Correcciones post Hito 4

### Documentación:

+ Se actualiza contenido del README, ahora el path para situarse con Docker está correctamente expresado.

### Wiki - Correciones:

+ Se actualiza la sección de Correcciones en la Wiki.
