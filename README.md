# Stephanie Espinoza – Bots, IA y automatización

Estudiante de 9.° ciclo de Ingeniería de Sistemas e Informática (UTP). Construyo bots y automatizaciones con Python, la API de OpenAI y Claude Code, y los dejo funcionando con pruebas, monitoreo y documentación.

**Demo en video (95 s):** https://youtu.be/ZmlQWjxbRcc

> Los proyectos 1 a 5 los trabajé en Altavelli, una startup tecnológica. Su código es privado, por eso aquí explico qué hacen y cómo están construidos. Puedo mostrarlos en vivo en una entrevista.

## 1. Bot de Telegram que actualiza la carta, la web y las TV de un negocio (en producción)

**Cliente:** La Sabrosita, heladería y restaurantes en Lima. **Web en vivo:** https://lasabrositacremoladas.com

**Antes:** la dueña armaba la carta a mano en Canva y escribía cada precio, con errores de tipeo. A veces no le alcanzaba el tiempo.

**Ahora:** publica el menú desde Telegram en **3 min 13 s** la primera vez y en **30 segundos** cuando repite el del día anterior.

### Cómo funciona

```mermaid
flowchart LR
  A[La dueña escribe en Telegram] --> B[El bot reconoce los platos y pide confirmación]
  B --> C[Genera la carta y guarda el menú con su fecha]
  C --> D[API de solo lectura]
  D --> E[Página web]
  D --> F[3 pantallas de TV]
```

### Qué hace el bot

| La dueña envía | El bot responde |
| --- | --- |
| «cambia chaufa por cabrito» | «¿Cambio Chaufa de pollo por Cabrito a la norteña con frijol?» |
| «hoy cerramos a las 3» | «¿Publico el aviso "Hoy cerramos a las 3 p. m."?» |
| «Se acabó» sobre un plato | Lo marca como agotado en la web y la TV |
| La foto de una copa de helado | Imagen publicitaria con titular, precio y texto para publicar, en unos 70 segundos |
| La captura de un pago por Yape | Lee los datos con visión y avisa a los administradores |

### Mi aporte

- **Decidí las reglas:** respetar el diseño original de sus cartas y que la IA nunca invente precios ni platos.
- **Dirigí el desarrollo con Claude Code:** escribí y revisé los prompts, revisé cada pull request e hice los merges. Claude Code escribió el código y las pruebas.
- **Probé y pedí correcciones:** encontré precios duplicados, fotos repetidas y un aviso de horario guardado como plato.
- **Lo puse en producción:** Docker, dominio, SSL, variables de entorno, monitoreo y respaldo diario.
- **Lo entregué al cliente:** configuré la TV y capacité a los dueños en su local, con una guía paso a paso.

Mi líder definió parte de los requisitos y aprobó los diseños.

### Control sobre la IA

- La IA responde en JSON y el código valida cada respuesta. Rechaza precios, ofertas o platos que no están en la carta.
- Una persona aprueba cada imagen antes de publicarla, el guion antes de grabar la voz y los pagos.

### Problemas que resolví

1. **Retiro del modelo de IA.** El reemplazo dejaba el producto entero en solo 1 de 3 imágenes. Comparé opciones con fotos reales y el modelo elegido acertó **39 de 39**, a unos US$ 0,002 por imagen.
2. **Afiches con dos precios.** Algunas fotos ya traían el precio impreso y el bot agregaba otro. Ahora la visión lo detecta y no lo repite. Se comprobó con pruebas automáticas.
3. **TV antigua.** No reproducía video y recortaba los bordes. Se añadió un modo de fotos y un margen de seguridad.

### Documentación

Guía de uso para los dueños, manual técnico, guía para restaurar un respaldo y checklist para sumar un cliente nuevo.

**Tecnologías:** Python, python-telegram-bot, FastAPI, SQLite, API de OpenAI (texto, visión, imagen, transcripción), ElevenLabs, Playwright, FFmpeg, HTML/CSS/JavaScript, Docker, Nginx, GitHub.

## 2. Monitoreo y respaldo automáticos (en producción)

**Problema:** enterarse de una falla antes de que el cliente la reporte.

- Revisión cada 2 minutos de la web, las pantallas, el bot, el certificado SSL y el disco. Avisa por Telegram tras dos fallos seguidos y al recuperarse.
- Respaldo diario de la base de datos y prueba semanal de restauración.

**Tecnologías:** Linux (systemd), Docker, API de Telegram, healthchecks.io.

## 3. Bot de solicitudes web (en producción)

**Problema:** no perder ninguna solicitud del formulario web y detectar posibles fraudes.

- **Qué hace:** avisa cada solicitud nueva en Telegram y la clasifica con un semáforo. Envía recordatorios a las 4 y a las 24 horas, y prepara un borrador de respuesta.
- **Control humano:** ningún borrador se envía al solicitante sin la aprobación de una persona.
- **Mi aporte:** pedí los recordatorios y borradores, aprobé criterios del semáforo, configuré el bot, la base de datos y los servidores, lo instalé y reporté errores. Claude Code escribió el código.
- **Un problema resuelto:** el hosting no lograba conectarse con Telegram. Se usó el VPS como intermediario y se comprobó con una solicitud real de prueba.
- **Tecnologías:** Node.js, PHP, MySQL, API de Telegram, GitHub Actions, VPS Linux.

## 4. Bot de monitoreo de un asistente de WhatsApp universitario (en producción)

- **Qué hace:** envía al equipo un reporte diario de las respuestas revisadas y las consultas pendientes. También recibe pedidos de cambio: Claude Code prepara la propuesta y una persona la aprueba antes de instalarla.
- **Mi aporte:** pruebas y propuestas de mejora. También probé y mejoré, junto con mi líder, la primera versión del módulo de expedientes. Cuestioné un reporte que contaba como errores las consultas que solo esperaban al coordinador, y aprobé separarlas.
- **Tecnologías:** Python, Flask, SQLite, API de Telegram, GitHub Actions.

## 5. Laboratorio de IA para talleres escolares (en desarrollo, demo lista)

**Qué hace:** la docente describe una idea y la IA crea un juego, una historia, una trivia o una página web. Antes de crear hace preguntas, y después permite editar el invento sin perderlo y descargarlo para usarlo sin internet.

**Criterio de uso de la IA**
- Los niños no escriben a la IA: lo hace la docente.
- En las pruebas la IA inventó datos en algunas trivias, así que la regla es verificarlas antes de usarlas.
- Hay límites de uso y un plan B para dar la clase sin internet.

**Despliegue automático:** cada cambio aprobado se publica con GitHub Actions, se verifica con una respuesta HTTP y avisa por Telegram si salió bien o falló.

**Tecnologías:** Next.js, PostgreSQL, Docker, Nginx, GitHub Actions, API de OpenAI.

## 6. YachayKard: gestión académica para colegios públicos (líder técnica, equipo de 4)

**Problema:** la asistencia, la conducta y las notas se registran por separado y a mano. El tutor suele enterarse tarde de que un alumno va mal.

- **Solución:** una aplicación web que reúne los tres registros, clasifica el riesgo de cada estudiante (bajo, medio o alto), prepara el aviso de WhatsApp para el apoderado y exporta las notas a la plantilla del SIAGIE.
- **Mi aporte:** líder técnica y responsable de usuarios, riesgo y alertas.
- **Resultado:** 31 de 32 requerimientos implementados, 158 pruebas y 75,9 % de cobertura en la capa de servicio.
- **Límite conocido:** el modelo de riesgo se entrenó con datos de prueba, no con datos reales de un colegio.
- **Tecnologías:** Jakarta EE 10, MySQL 8, Weka (J48), Apache POI, JUnit, Mockito, GitHub Actions, SonarQube Cloud.
- **Código público:** https://github.com/Stephanie-ec/YachayKard

## 7. Alerta temprana de riesgo académico con Machine Learning (proyecto grupal)

**Problema:** los estudiantes en riesgo de desaprobar o abandonar un curso suelen detectarse tarde.

- **Solución:** un prototipo que analiza cada semana los días activos y los clics en el aula virtual, y asigna una alerta roja, amarilla o verde.
- **Datos:** dataset público OULAD, con 26 358 estudiantes y más de 10,6 millones de registros de clics. Ningún estudiante se repite entre entrenamiento y prueba.
- **Decisión:** comparamos cinco modelos y elegimos Regresión Logística. Fue la que más casos en riesgo detectó (recall de 70,16 %), es fácil de interpretar y quedó a menos de 0,01 del mejor ROC-AUC (0,7806 frente a 0,7896 de XGBoost).
- **Tecnologías:** Python, Google Colab, scikit-learn, XGBoost, metodología CRISP-DM.

## 8. TallerClaro: asistente contable con IA (PayPal AI Hackathon 2026, equipo de 4)

- **Producto:** cotizaciones con IA, pagos con PayPal y contabilidad sencilla para talleres de carpintería.
- **Mi aporte:** base del frontend en React, pantalla de pedidos, asistente contable con IA y documentación de la demo.
- **Código público:** https://github.com/FerLpz55/PayPalAIHackathon-

## 9. ArtDent: citas para una clínica dental (proyecto grupal)

**Problema:** la clínica coordinaba todo por teléfono y agenda física, con cruces de horario e inasistencias.

- **Solución:** el paciente reserva desde la web sin crear una cuenta y registra su pago. La secretaria no puede aprobar una reserva sin pago registrado.
- **Asistente virtual:** recomienda un servicio según los síntomas, con la API de Gemini o con reglas por palabras clave si no está disponible.
- **Tecnologías:** Java (Servlets, JSP), JDBC con HikariCP, MySQL 8, Mercado Pago (sandbox), Docker, Tomcat 9.
- **Código público:** https://github.com/Stephanie-ec/artdent-sistema-citas

## Cómo trabajo con Claude Code

1. Defino el problema y escribo el pedido con sus condiciones.
2. Claude Code construye, prueba y corrige en una rama aparte.
3. Reviso las capturas y las pruebas en el pull request antes de aprobarlo.
4. Pruebo en un bot de prueba y recién después se despliega.
5. Dejo registrado qué cambió y qué falta.

## Contacto

espinozachavez.stephanie@gmail.com · [LinkedIn](https://linkedin.com/in/stephaniespinoza)
