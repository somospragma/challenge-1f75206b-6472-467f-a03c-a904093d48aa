# Automatización de pruebas en una aplicación móvil de finanzas

El equipo de desarrollo de una aplicación móvil de finanzas necesita implementar un proceso de automatización para sus pruebas. La aplicación permite a los usuarios realizar transferencias, consultar su saldo y ver su historial de transacciones. El objetivo es garantizar que las funcionalidades críticas de la aplicación se prueben de manera eficiente y consistente.

## Informacion General

| Campo | Valor |
|-------|-------|
| **Tema** | Automatización de pruebas móviles |
| **Nivel** | junior-l1 |
| **Tipo** | practical |
| **Tiempo estimado** | 3-4 horas |

## Fases del Reto

### Fase 0: Configuración del Proyecto

**Objetivo:** Obtener el proyecto base funcional enviando el Código Base a un asistente de IA, que lo analizará, corregirá errores y generará un ZIP listo para usar.

**Tiempo estimado:** 15-30 minutos

**Instrucciones:**

- Asegúrate de tener instalado para ejecutar el proyecto: JDK 17+, Maven 3.9+, IDE con soporte Java.
- Copia todo el contenido del campo **Código Base** de este reto — incluyendo el texto de instrucciones que aparece al inicio.
- Abre un asistente de IA (Claude en claude.ai, ChatGPT o Gemini — se recomienda Claude), pega el contenido copiado en el chat y envíalo.
- El asistente analizará los archivos, corregirá errores y generará un archivo ZIP descargable. Descárgalo y extráelo en la carpeta donde quieras trabajar.
- Ejecuta `mvn compile` en la raíz. Si no hay errores, estás listo.

**Entregable:** El proyecto compila/arranca sin errores.

<details>
<summary>Pistas de conocimiento</summary>

- Copia el Código Base completo incluyendo el texto de instrucciones al inicio — esas instrucciones le indican al asistente exactamente qué hacer con los archivos.
- Si el asistente no genera el ZIP automáticamente al terminar el análisis, escríbele: "genera el ZIP ahora".
- Si el proyecto tiene errores al arrancar, comparte el mensaje de error con el mismo asistente para que lo corrija.

</details>

### Fase 1: Configuración del entorno de pruebas

**Objetivo:** Preparar el entorno para ejecutar pruebas automatizadas en la aplicación móvil.

**Tiempo estimado:** 1 hora

**Instrucciones:**

- Identificar las herramientas necesarias para la automatización de pruebas en un sistema operativo móvil.
- Configurar el entorno de desarrollo para que sea compatible con la ejecución de pruebas automatizadas.

**Entregable:** Entorno de pruebas configurado y listo para la ejecución de scripts de prueba.

<details>
<summary>Pistas de conocimiento</summary>

- Recuerda que el entorno debe ser compatible con el sistema operativo de la aplicación que se va a probar.
- Investiga las mejores prácticas para configurar un entorno de pruebas eficiente.

</details>

### Fase 2: Creación de scripts de prueba

**Objetivo:** Desarrollar scripts de prueba para las funcionalidades críticas de la aplicación.

**Tiempo estimado:** 2 horas

**Instrucciones:**

- Identificar las funcionalidades críticas de la aplicación que deben ser probadas.
- Crear scripts de prueba que cubran al menos una transferencia, una consulta de saldo y una visualización del historial de transacciones.

**Entregable:** Scripts de prueba funcionales para las funcionalidades identificadas.

<details>
<summary>Pistas de conocimiento</summary>

- Recuerda que los scripts de prueba deben ser claros, concisos y cubrir los casos de uso más importantes de la aplicación.
- Investiga cómo escribir scripts de prueba que sean fáciles de mantener y escalables.

</details>

## Dimensiones Evaluadas

- **queEs**: ¿Qué es la automatización de pruebas móviles y por qué es importante para el desarrollo de aplicaciones?
- **paraQueSirve**: ¿Para qué sirven los scripts de prueba en el proceso de automatización de pruebas móviles?
- **comoSeUsa**: ¿Cómo se usan las herramientas de automatización de pruebas para crear scripts efectivos?
- **erroresComunes**: ¿Cuáles son los errores comunes al escribir scripts de prueba para aplicaciones móviles y cómo se pueden evitar?

## Criterios de Evaluacion

- Entorno de pruebas configurado correctamente.
- Scripts de prueba funcionales para transferencias, consultas de saldo y visualización de historial de transacciones.
- Scripts de prueba claros, concisos y que cubren los casos de uso más importantes de la aplicación.

---

*Reto generado automaticamente por Challenge Generator - Pragma*
