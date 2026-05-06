# Incidentes de seguridad. U3 - Investigación de incidentes

**Duración:** 2 horas, **Puntuación:** 15 puntos

## Identificación

- Nombre:
- DNI:
- Correo electrónico:

## Instrucciones

- Responde de forma clara, ordenada y técnica.
- Justifica las respuestas cuando se te pida explicar, elegir o aplicar una medida.
- Usa la terminología trabajada en teoría y en prácticas: evidencias, IoC, investigación, MISP, TLP y contención.
- En las preguntas con supuesto, aplica la respuesta al caso descrito. No basta con copiar una definición general.
- En las tablas, completa todas las filas con respuestas coherentes y breves. Si prefieres puedes contestar fuera de la tabla, pero asegúrate de indicar claramente a qué fila corresponde cada respuesta.
- Se valorará la precisión técnica, la relación con el criterio de evaluación y la capacidad para aplicar los conceptos a un incidente realista.

## Examen

**CE3.a** [2]

1. ¿Qué es RFC 3227? Explícalo de forma detallada. [1]
2. ¿Qué principios sigue? [1]

**CE3.b** [2]

3. Identifica 5 tipos de evidencias y explica qué suelen aportar. [1]
4. ¿Qué es un IoC y cuándo aporta valor? [1]

**CE3.c** [6]

5. Eres una analista senior en un equipo de respuesta y tu compañero junior te pregunta qué son MITRE ATT&CK y RE&CT. Explícaselo e indica 2 casos en los que usarías ATT&CK y 2 casos en los que usarías RE&CT. [1]
6. Lista y describe los tipos de investigación de incidentes según profundidad, tiempo y esfuerzo necesarios. [1]
7. Las 10 fases de trabajo en una investigación:

SUPUESTO: Una persona usuaria comunica que ha recibido un correo aparentemente legítimo del banco o de un servicio interno, ha abierto el mensaje y ha pulsado un enlace o ha descargado un adjunto. Poco después, el equipo muestra actividad anómala o el SOC detecta tráfico sospechoso.

Según el supuesto anterior:

   a. Antes de avanzar con la investigación completa, ¿qué harías primero y por qué? [1]
   b. A continuación, indica cada fase y cuál sería su objetivo en una línea. [3]

| **Fase de la investigación** | **Aplicación al caso de *phishing***  |
|------------------------------|---------------------------------------|
|                              |                                       |
|                              |                                       |

**CE3.d** [3]

9. ¿Qué es MISP y cuál es su modelo de datos? [1]
10. Sobre TLP, rellena el *TLP orientativo* y el *motivo*. [2]

SUPUESTO: Una empresa detecta varios correos de *phishing* con un enlace a una página de captura de credenciales. Un usuario ha introducido sus datos y poco después se observan accesos sospechosos al correo corporativo. El equipo interno aísla el endpoint, resetea la contraseña y necesita coordinarse con terceros.

La información podría intercambiarse así:

| **Destinatario**           | **Información compartida**                                       | **TLP orientativo** | **Motivo** |
|----------------------------|------------------------------------------------------------------|---------------------|------------|
| Proveedor de correo        | remitentes, mensajes, URL, usuarios afectados, ventana temporal  |                     |            |
| MSSP o equipo IR externo   | IoC, cronología resumida, actividad observada, medidas aplicadas |                     |            |
| CERT o CSIRT de referencia | campaña, observables, impacto resumido, solicitud de apoyo       |                     |            |
| Comunicación pública       | aviso preventivo sin datos internos de la víctima                |                     |            |

**CE3.e** [2]

11. Tu compañero junior te pregunta sobre las medidas de contención por capas y cuándo conviene aplicarlas. ¿Cuáles son? Por cada capa, indica al menos dos ejemplos de contención a corto plazo y dos ejemplos de contención a largo plazo. [2]
