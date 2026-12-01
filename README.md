# App Jurídica Laboral

## Índice

1. [Descripción del producto](#1-descripción-del-producto)
2. [Usuarios y clientes](#2-usuarios-y-clientes)
3. [Necesidad de la aplicación y propuesta de valor](#3-necesidad-de-la-aplicación-y-propuesta-de-valor)
4. [Innovación](#4-innovación)
5. [Evolución de requisitos, historias de usuario y casos de uso](#5-evolución-de-requisitos-historias-de-usuario-y-casos-de-uso)
   - 5.1. [Evolución de requisitos](#51-evolución-de-requisitos)
   - 5.2. [Evolución de historias de usuario y casos de uso](#52-evolución-de-historias-de-usuario-y-casos-de-uso)
6. [Evolución del diseño y prompts utilizados](#6-evolución-del-diseño-y-prompts-utilizados)
7. [Pruebas informales y resultados](#7-pruebas-informales-y-resultados)
8. [Producto final](#8-producto-final)
   - 8.1. [Listado final de requerimientos](#81-listado-final-de-requerimientos)
   - 8.2. [Diseño final](#82-diseño-final)
   - 8.3. [Casos de uso e historias de usuario finales](#83-casos-de-uso-e-historias-de-usuario-finales)
   - 8.4. [Producto desplegado](#84-producto-desplegado)
9. [Videos de presentación](#9-videos-de-presentación)
10. [Descripción del proceso, documentación y métrica de contribución](#10-descripción-del-proceso-documentación-y-métrica-de-contribución)
    - 10.1. [Descripción del proceso](#101-descripción-del-proceso)
    - 10.2. [Documentación completa](#102-documentación-completa)
    - 10.3. [Métrica de contribución](#103-métrica-de-contribución)

---

## 1. Descripción del producto

- **Objetivo:** Desarrollar una aplicación web que brinde información clara, guías procesales y estructuras de cálculo automatizadas sobre derechos laborales en México, con el fin de orientar a los trabajadores y prevenir abusos contractuales.
- **Alcance:** El sistema abarca el cálculo proporcional de aguinaldo, vacaciones y prima vacacional; el comparativo detallado entre finiquito por renuncia voluntaria y liquidación por despido injustificado; la evaluación de riesgos contractuales mediante un cuestionario interactivo tipo semáforo; una guía paso a paso del procedimiento laboral mexicano; y la generación de documentos y escritos de orientación en formato PDF.
- **Limitaciones:** La aplicación es estrictamente informativa y de orientación preventiva para agilizar trámites y consultas. No almacena información personal en bases de datos externas y **no sustituye la asesoría ni la representación formal de un abogado laboralista**.

---

## 2. Usuarios y clientes

El ecosistema de **App Jurídica Laboral** está diseñado para responder a las necesidades de distintos actores dentro de la relación laboral en México:

- **Usuarios primarios:**
  - **Estudiantes y recién egresados:** Alumnos universitarios de último año, prestadores de servicio social y jóvenes profesionistas (en áreas como Derecho, Contaduría, Administración, Recursos Humanos o ingenierías) que se enfrentan a su primer empleo formal o practican cálculos laborales con fundamento en la Ley Federal del Trabajo (LFT).
  - **Trabajadores:** Empleados en activo o en proceso de separación laboral que requieren calcular prestaciones, contrastar finiquito contra liquidación, auditar cláusulas abusivas y conocer la ruta para exigir sus derechos.
- **Usuarios secundarios y potenciales:**
  - **Abogados laboralistas:** Profesionales que buscan agilizar estimaciones numéricas preliminares y referencias rápidas de la normativa vigente.
  - **Empresas y áreas de Recursos Humanos (RRHH):** Personal encargado de emitir finiquitos conforme a derecho y prevenir contingencias o litigios laborales.
- **Perfiles y escenarios clave:** Jóvenes y trabajadores expuestos a riesgo económico por desinformación (firma de hojas en blanco o pagarés, salario subregistrado ante el IMSS, horas extras no pagadas o renuncias forzadas) que requieren una herramienta accesible, clara y confidencial en momentos de incertidumbre laboral.

---

## 3. Necesidad de la aplicación y propuesta de valor

### Problemática identificada

Los estudiantes universitarios, recién egresados y trabajadores jóvenes enfrentan una elevada vulnerabilidad financiera y legal al incorporarse al mercado laboral formal debido al desconocimiento de la legislación vigente. Consultar directamente la Ley Federal del Trabajo resulta complejo y poco práctico para personas sin formación jurídica, lo que favorece que se pasen por alto anomalías como la firma de documentos en blanco, descuentos indebidos o pagos incompletos al terminar una relación laboral.

Para validar la existencia y magnitud de esta necesidad antes de diseñar la solución, el equipo realizó un análisis del problema mediante una encuesta estructurada de 20 preguntas dividida en cuatro bloques (conocimientos básicos, contratos y prestaciones, anomalías laborales y defensa legal) aplicada a estudiantes y egresados. A partir de este estudio se confirmó la necesidad real de desarrollar la herramienta y se obtuvo el siguiente documento:

- **Documento de análisis del problema:** [Ver Análisis del problema](./Analisis%20del%20problema.docx)

### Propuesta de valor

**App Jurídica Laboral** traduce la complejidad de la Constitución (Artículo 123) y la Ley Federal del Trabajo en herramientas prácticas, transparentes y de uso inmediato:

- **Cálculos fundamentados al instante:** Permite obtener estimaciones desglosadas de prestaciones, finiquito y liquidación en segundos, citando los artículos aplicables y los supuestos utilizados en cada operación.
- **Prevención interactiva de abusos:** Incluye un auditor de contratos con semáforo de riesgo que alerta sobre prácticas ilícitas comunes y explica sus implicaciones legales.
- **Orientación accionable:** Guía paso a paso por las cinco etapas del proceso laboral mexicano y permite generar formatos y escritos en PDF listos para su revisión.
- **Privacidad total:** Funciona sin registro ni envío de datos personales o de empresas a servidores externos, eliminando el temor a represalias laborales.

---

## 4. Innovación

### Contribución clara ante una necesidad identificada

La contribución central de **App Jurídica Laboral** radica en atacar de forma directa una brecha real detectada en nuestra investigación de usuarios: la asimetría de información entre empleadores y jóvenes trabajadores en México. En lugar de ofrecer información legal pasiva o cálculos aislados sin contexto, la aplicación convierte la normativa laboral mexicana en un ecosistema digital preventivo, comprensible y orientado a la acción inmediata.

### Diferenciación frente a propuestas existentes

Las alternativas actuales en el mercado suelen dividirse en tres extremos poco prácticos para un trabajador promedio:

1. **Portales gubernamentales y textos legales oficiales:** Contienen información verídica, pero extensa, técnica y fragmentada, difícil de interpretar en momentos de urgencia.
2. **Calculadoras web genéricas:** Arrojan una cifra aproximada sin explicar de dónde sale el monto, sin distinguir adecuadamente entre renuncia y despido, sin citar fundamento legal y, en muchos casos, saturadas de publicidad o solicitudes de registro.
3. **Despachos privados y asesorías pagadas:** Representan una barrera económica para estudiantes, recién egresados o trabajadores recién despedidos que solo necesitan un diagnóstico inicial.

### ¿Qué incluye este producto que no hacen otros?

- **Integración integral en un solo flujo gratuito y sin registro:** Reúne cinco herramientas complementarias en una misma plataforma —cálculo de prestaciones proporcionales, comparativo lado a lado de finiquito vs. liquidación con fechas exactas, auditor contractual con semáforo de riesgo, ruta procesal paso a paso y generador de escritos en PDF con fecha dinámica— sin exigir cuentas ni capturar datos en servidores externos.
- **Transparencia jurídica pedagógica:** Cada monto, alerta y etapa muestra el fundamento legal exacto (Art. 123 constitucional y artículos vigentes de la LFT) traducido a lenguaje cotidiano, diferenciando claramente entre cálculo estimado, supuestos aplicados y alcance informativo.
- **Enfoque inclusivo para estudiantes y servicio social:** Además de trabajadores, abogados y empresas, contempla explícitamente a estudiantes en servicio social o cierre de carrera como usuarios que utilizan la plataforma para formación práctica y orientación básica.
- **Diseño validado iterativamente con usuarios reales e IA:** La interfaz se depuró a partir de pruebas reales en escritorio y dispositivos móviles, eliminando tecnicismos, botones redundantes y ambigüedades visuales bajo una estética formal y accesible.

### Originalidad de la contribución

La originalidad del producto no depende de una sola función aislada, sino de la **convergencia entre rigor normativo mexicano, privacidad por diseño (procesamiento local sin registro) y alfabetización legal interactiva**. Al transformar el cumplimiento de la LFT en una experiencia visual guiada que educa al usuario mientras protege su identidad y agiliza trámites reales, la aplicación logra una propuesta de alto impacto social y práctico frente a las soluciones tradicionales.

---

## 5. Evolución de requisitos, historias de usuario y casos de uso

### 5.1. Evolución de requisitos

A lo largo del desarrollo del proyecto, los requisitos funcionales y no funcionales evolucionaron de forma iterativa en tres etapas principales: una especificación inicial derivada de la encuesta de análisis (20 al 30 de septiembre de 2026), un refinamiento orientado a precisión, verificabilidad y manejo de excepciones (25 al 26 de octubre de 2026), y una consolidación final (27 al 29 de noviembre de 2026) nutrida por la retroalimentación de las pruebas con usuarios reales. En el siguiente documento se detalla paso a paso la evolución completa de los requisitos funcionales y no funcionales hasta su estado definitivo:

- **Documento completo:** [Evolución de requisitos.docx](https://github.com/Ivanmagallona/App-Jur-dica-Laboral/blob/main/Tercera%20Entrega/Evolución%20de%20requisitos.pdf)

### 5.2. Evolución de historias de usuario y casos de uso

De manera paralela al refinamiento de requisitos, las historias de usuario y los casos de uso maduraron desde definiciones breves iniciales (3 historias de usuario y 2 casos de uso básicos) hasta un conjunto estructurado de 5 historias de usuario con criterios de aceptación y manejo explícito de excepciones, junto con un caso de uso general que engloba los 6 flujos principales del sistema (`UC-01` a `UC-06`). A continuación se puede consultar el documento que registra dicha evolución:

- **Documento completo:** [Evolución de historias de usuario y casos de uso.docx](https://github.com/Ivanmagallona/App-Jur-dica-Laboral/blob/main/Tercera%20Entrega/Evolución%20de%20historias%20de%20usuario%20y%20casos%20de%20uso.pdf)

---

## 6. Evolución del diseño y prompts utilizados

El diseño de la interfaz de **App Jurídica Laboral** se construyó y perfeccionó de manera progresiva con apoyo de herramientas de inteligencia artificial. Se partió de un primer prototipo web de temática oscura y azul desplegado para pruebas iniciales ([Ver prototipo inicial](https://lis-isra.github.io/App-Juridica-Laboral/)), el cual posteriormente evolucionó a través de 7 iteraciones de *prompts* basados en hallazgos de usabilidad hacia un diseño sobrio tipo despacho jurídico (oscuro, blanco hueso y acentos dorados), con navegación simplificada, nombres de módulos intuitivos y experiencia optimizada para dispositivos móviles.

En los siguientes documentos se detallan tanto la evolución visual mapeada contra cada requisito como los *prompts* exactos utilizados en cada etapa:

- **Evolución visual y trazabilidad con requisitos:** [Evolución del diseño.docx](https://github.com/Ivanmagallona/App-Jur-dica-Laboral/blob/main/Tercera%20Entrega/Evolución%20del%20diseño.pdf)
- **Historial completo de prompts utilizados:** [Prompt.docx](https://github.com/Ivanmagallona/App-Jur-dica-Laboral/blob/main/Tercera%20Entrega/Prompt.pdf)

---

## 7. Pruebas informales y resultados

Con el propósito de validar tanto el comportamiento técnico como la usabilidad real de la plataforma antes de su versión definitiva, se ejecutó una fase de pruebas informales dividida en dos etapas: primero con perfiles simulados mediante inteligencia artificial para comprobar las funciones base, y posteriormente una prueba piloto con seis participantes humanos reales mediante un instrumento estructurado de cinco tareas prácticas y escala de usabilidad.

A partir de los resultados obtenidos se identificaron áreas clave de mejora —como simplificar tecnicismos legales, mejorar la claridad de los plazos de prescripción, resaltar el acceso a los módulos desde el inicio, optimizar el contraste de colores, agrandar elementos interactivos y agilizar la navegación móvil—, las cuales motivaron directamente los ajustes del diseño y requisitos finales.

- **Documento de pruebas e instrumento completo:** [Pruebas informales.docx](https://github.com/Ivanmagallona/App-Jur-dica-Laboral/blob/main/Tercera%20Entrega/Pruebas%20informales.pdf)
- **Formulario de evaluación aplicado:** [Ver Google Forms de pruebas](https://docs.google.com/forms/d/e/1FAIpQLSfcFrHrATP0XqKT4FJd0Deoklghmrvq9mCwn5Y37k0OSy9zbw/viewform?usp=publish-editor)
- **Desglose de respuestas obtenidas:** [Ver hoja de resultados en Google Sheets](https://docs.google.com/spreadsheets/d/1i0vQ9oxuS2GL0gJ7IIpb7O_f3IUUi4jFH-60mfyVV3k/edit?usp=sharing)

---

## 8. Producto final

A continuación se presenta la consolidación final de **App Jurídica Laboral** (29 de noviembre de 2026), integrando el listado definitivo de requerimientos, la correspondencia del diseño final, los casos de uso e historias de usuario finales y el enlace a la aplicación desplegada.

### 8.1. Listado final de requerimientos

#### 8.1.1. Requisitos funcionales (RF)

| ID | Requisito | Descripción detallada (Estado final) | Prioridad |
| :---: | :--- | :--- | :---: |
| **RF-01** | Cálculo de prestaciones proporcionales | Permitir al usuario ingresar datos laborales para calcular aguinaldo y prima vacacional proporcionales. | Alta |
| **RF-02** | Desglose de cálculos | Presentar el desglose detallado de conceptos, importes y datos utilizados en cada operación. | Alta |
| **RF-03** | Comparativa de terminación laboral | Comparar los escenarios y montos correspondientes a renuncia voluntaria contra despido. | Alta |
| **RF-04** | Cuestionario de riesgos contractuales | Evaluar riesgos en el contrato laboral mediante un cuestionario con explicación de alertas detectadas. | Alta |
| **RF-05** | Guía visual del procedimiento laboral | Mostrar una guía visual sobre las etapas de conciliación y el procedimiento laboral. | Alta |
| **RF-06** | Plantillas y generación de PDF | Proveer plantillas de documentos laborales y permitir su descarga en formato PDF. | Media |
| **RF-07** | Fuentes legales y advertencias | Incluir las referencias normativas aplicables (LFT) y advertencias de verificación de datos. | Alta |
| **RF-08** | Alcance informativo y asesoría profesional | Mostrar en la descripción de inicio que la plataforma funciona como una herramienta de apoyo para agilizar trámites y no sustituye la asesoría de un abogado profesional. | Alta |
| **RF-09** | Navegación clara y estructurada | Organizar la barra superior agrupando las vistas bajo el botón "Secciones" junto a "Soporte" (dividido en 3 partes), eliminando enlaces redundantes en el pie de página. | Media |
| **RF-10** | Pantalla de inicio y perfiles de usuario | Mostrar una instrucción inicial que invite a abrir "Módulos" (eliminando el botón "Calcular Liquidación" y la franja negra inferior) y ofrecer cuatro perfiles de usuario: Trabajador, Abogado, Empresa/RRHH y Estudiantes (servicio social o egresados). | Media |
| **RF-11** | Controles de retorno y barra superior | Eliminar el botón "Liquidación" de la barra superior y el botón duplicado "Volver al menú principal", incorporando un botón visible de "Regresar a Inicio" dentro de cada módulo. | Media |

#### 8.1.2. Requisitos no funcionales (RNF)

| ID | Categoría | Descripción del requisito |
| :---: | :--- | :--- |
| **RNF-01** | Estética y coherencia visual | El sistema deberá presentar un diseño sobrio y formal con estilo de despacho jurídico, evitando colores neón y franjas vacías. |
| **RNF-02** | Usabilidad y claridad de navegación | La interfaz y los resultados deberán emplear lenguaje claro, etiquetas comprensibles, explicaciones de los conceptos jurídicos, botones y nombres de módulos evidentes, guías de uso claras y evitar botones duplicados. |
| **RNF-03** | Diseño responsivo y experiencia móvil | La interfaz deberá adaptarse a computadoras, tabletas y teléfonos móviles sin perder el acceso a funciones principales, evitando desbordamientos horizontales, centrando "Secciones" y "Soporte" en escritorio y asegurando su visibilidad inmediata en dispositivos móviles. |
| **RNF-04** | Integridad del código y claridad normativa | Las fórmulas, reglas de negocio y textos legales deberán mantenerse organizados para actualizarse sin afectar otros módulos, limitando las modificaciones en el código a lo estrictamente necesario y presentando los artículos legales de forma comprensible. |
| **RNF-05** | Privacidad y seguridad de datos | El sistema no deberá transmitir datos personales o contractuales a servicios externos sin autorización expresa, y deberá validar todos los datos ingresados antes de calcular o generar documentos para evitar valores inválidos. |
| **RNF-06** | Confiabilidad y transparencia | El sistema deberá impedir resultados cuando falten datos obligatorios o existan inconsistencias, distinguiendo siempre entre información calculada, supuestos y orientación general sin presentarse como resolución jurídica definitiva. |
| **RNF-07** | Rendimiento | Los cálculos deberán completarse en menos de 3 segundos en el entorno de prueba definido, excluyendo servicios externos y operaciones fuera del control del módulo. |

### 8.2. Diseño final

La interfaz definitiva implementa y evidencia el cumplimiento de los requisitos establecidos en cada vista de la aplicación:

- **RF-01 (Cálculo de prestaciones proporcionales):** Formulario de *Cálculo de Aguinaldo y Vacaciones* que permite ingresar sueldo mensual, días laborados en el año y días de vacaciones conforme al Art. 76 de la LFT.
- **RF-02 (Desglose de cálculos):** Panel de resultados que presenta el total de prestaciones proporcionales y el desglose individual de salario diario, aguinaldo proporcional, vacaciones proporcionales y prima vacacional (25%), citando los artículos aplicables.
- **RF-03 (Comparativa de terminación laboral):** Módulo *Calcular Finiquito y Liquidación Legal* con captura de fechas exactas (día/mes/año), aviso destacado de cálculo proporcional y comparativo lado a lado entre finiquito por renuncia y liquidación legal por despido injustificado, incluyendo la diferencia económica entre ambos escenarios.
- **RF-04 (Cuestionario de riesgos contractuales):** Módulo *Revisar Riesgos de mi Contrato* con cuestionario interactivo de cinco puntos clave (documentos en blanco o pagarés, salario real vs. IMSS, jornada y horas extras, descuentos y multas, y prestaciones de ley), botones diferenciados Sí (verde) / No (rojo) y semáforo visual de riesgo con explicación jurídica.
- **RF-05 (Guía visual del procedimiento laboral):** Módulo *Pasos para Presentar una Demanda* con secuencia interactiva numerada del Paso 01 al Paso 05 (Conciliación, Constancia, Demanda, Preliminar y Juicio), conectores visuales, plazos legales y despliegue inmediato del detalle en computadora y celular.
- **RF-06 (Plantillas y generación de PDF):** Módulo *Crear Escritos y Formatos en PDF* con selección de plantilla, vista previa en tiempo real con la fecha actual del sistema y botón de descarga directa en formato PDF.
- **RF-07 (Fuentes legales y advertencias):** Sección *Normativa* con los *Criterios Jurídicos de la Plataforma* (indemnización constitucional, prescripción de acciones laborales de 2 meses y secreto profesional) y apartado desplegable de fundamento legal y fórmulas basadas en el Art. 123 constitucional y la LFT.
- **RF-08 (Alcance informativo y asesoría profesional):** Mensaje explícito en la tarjeta principal de *Inicio* que aclara que el asesor jurídico no sustituye a un abogado o asesor presencial, sino que agiliza diversos trámites.
- **RF-09 (Navegación clara y estructurada):** Barra superior centrada y organizada bajo los rótulos **Secciones** (Inicio, Usuarios, Módulos, Normativa) y **Soporte**, eliminando franjas y enlaces redundantes en el pie de página.
- **RF-10 (Pantalla de inicio y perfiles de usuario):** Vista inicial limpia con invitación directa a abrir *Módulos* (sin el botón redundante "Calcular Liquidación" ni la franja negra inferior) y sección de *Usuarios* con los cuatro perfiles: Trabajador, Abogado, Empresa/RRHH y Estudiantes (servicio social y egresados).
- **RF-11 (Controles de retorno y barra superior):** Eliminación del botón "Liquidación" en la barra superior y del botón duplicado "Volver al menú principal", incorporando controles visibles de **Regresar a Inicio** y **Regresar a Módulos** dentro de cada vista.
- **RNF-03 (Diseño responsivo y experiencia móvil):** Adaptación completa para teléfonos móviles, tabletas y escritorio sin desbordamientos horizontales, con menú hamburguesa estructurado en *Secciones* y *Soporte*, tarjetas numeradas de módulos fáciles de distinguir y vista inmediata de cada etapa procesal en pantalla pequeña.

### 8.3. Casos de uso e historias de usuario finales

Estos artefactos representan las funcionalidades principales del sistema y describen las necesidades que busca satisfacer para los usuarios. Las historias de usuario incluyen sus respectivos criterios de aceptación y excepciones, con el propósito de establecer las condiciones que debe cumplir el sistema y el comportamiento esperado ante situaciones que puedan impedir completar una operación.

#### 8.3.1. Historias de usuario finales

**HU-01. Calcular prestaciones laborales**
- **Historia:** Como joven profesionista, quiero ingresar mis datos laborales para conocer una estimación de las prestaciones que me corresponden.
- **Criterios de aceptación:**
  - El sistema solicita los datos necesarios para el cálculo seleccionado.
  - Los campos obligatorios se identifican claramente.
  - El sistema muestra los conceptos calculados y sus importes por separado.
  - El resultado explica los supuestos utilizados y muestra una advertencia informativa.
- **Excepciones:**
  - Si falta un dato obligatorio, se solicita completarlo.
  - Si una fecha es inválida o existe una inconsistencia, se muestra un mensaje explicativo.
  - Si no puede determinarse un concepto con la información disponible, se indica que requiere revisión.

**HU-02. Comparar finiquito y liquidación**
- **Historia:** Como trabajador que necesita comprender las consecuencias económicas de una separación laboral, quiero comparar los escenarios aplicables para conocer sus diferencias.
- **Criterios de aceptación:**
  - El usuario puede seleccionar el escenario que desea analizar.
  - El sistema presenta los conceptos considerados en cada escenario.
  - Se muestran los importes individuales y los totales estimados.
  - Se explican los datos y supuestos que afectan la comparación.
- **Excepciones:**
  - Si no hay información suficiente para distinguir el escenario, el sistema solicita datos adicionales.
  - Si el usuario introduce un salario o periodo inválido, el cálculo no se ejecuta.
  - Si la aplicación no puede determinar la procedencia de un concepto, lo señala sin asegurar que el importe sea definitivo.

**HU-03. Revisar un contrato laboral**
- **Historia:** Como persona que está por aceptar un empleo, quiero responder un cuestionario sobre las condiciones de mi contrato para identificar posibles señales de riesgo.
- **Criterios de aceptación:**
  - El sistema presenta preguntas claras sobre condiciones contractuales relevantes.
  - Cada respuesta permite identificar las alertas correspondientes.
  - El resultado explica por qué una respuesta puede representar un riesgo.
  - Se ofrecen recomendaciones generales para buscar orientación profesional.
- **Excepciones:**
  - Si el cuestionario queda incompleto, el sistema identifica las preguntas pendientes.
  - Si las respuestas son contradictorias, solicita confirmación.
  - Si la información no permite evaluar una cláusula, el sistema indica que se necesita una revisión individual.

**HU-04. Consultar la ruta procesal laboral**
- **Historia:** Como trabajador que desconoce el procedimiento para resolver un conflicto laboral, quiero consultar una guía de etapas para comprender los pasos generales que puedo seguir.
- **Criterios de aceptación:**
  - La aplicación presenta las etapas en orden comprensible.
  - Cada etapa incluye una explicación de su finalidad.
  - Se identifican las etapas o supuestos en los que pueden existir excepciones.
  - Se proporcionan referencias a fuentes oficiales cuando corresponda.
- **Excepciones:**
  - Si el procedimiento depende de la naturaleza del conflicto, se solicita o aclara la información necesaria.
  - Si una etapa tiene excepciones legales, la guía no la presenta como obligatoria para todos los casos.
  - Si no puede verificarse una referencia, se informa que necesita actualización.

**HU-05. Generar un documento PDF**
- **Historia:** Como usuario que necesita preparar un documento de orientación laboral, quiero completar una plantilla y descargarla en PDF para disponer de un archivo que pueda revisar.
- **Criterios de aceptación:**
  - El usuario puede seleccionar una plantilla disponible.
  - El sistema solicita los datos requeridos por la plantilla.
  - Se permite revisar el contenido antes de generarlo.
  - El PDF descargado contiene la información proporcionada y conserva un formato legible.
- **Excepciones:**
  - Si faltan datos obligatorios, no se genera el documento hasta completarlos.
  - Si ocurre un error durante la generación, se muestra un mensaje y se permite intentar nuevamente.
  - El documento indica, cuando corresponda, que es un modelo orientativo y no un documento válido para cualquier situación jurídica.

#### 8.3.2. Caso de uso general

- **Nombre:** Uso general de la aplicación Jurídica Laboral.
- **Actor principal:** Usuario de la aplicación.
- **Actores externos potenciales:** Fuentes oficiales de información jurídica, cuando la función correspondiente las consulte.
- **Casos de uso principales:**

| Identificador | Caso de uso | Descripción |
| :---: | :--- | :--- |
| **UC-01** | Calcular prestaciones laborales | Permitir ingresar datos laborales y obtener una estimación de prestaciones. |
| **UC-02** | Comparar finiquito y liquidación | Permite comparar los escenarios de renuncia voluntaria y despido. |
| **UC-03** | Evaluar riesgos contractuales | Permite responder un cuestionario para identificar posibles riesgos en un contrato laboral. |
| **UC-04** | Consultar la ruta procesal | Permite consultar las etapas generales de un procedimiento laboral. |
| **UC-05** | Generar y descargar documentos | Permite completar plantillas y obtener documentos en un formato PDF. |
| **UC-06** | Consultar fuentes y advertencias jurídicas | Permite revisar referencias legales y advertencias relacionadas con la información presentada. |

#### 8.3.3. Diagrama de casos de uso

![Diagrama de casos de uso](img/diagrama_casos_de_uso.png)

### 8.4. Producto desplegado

A continuación se encuentra el acceso directo a la aplicación final desplegada, desarrollada con base en la evolución del diseño y en cada uno de los requisitos consolidados:

- **Aplicación web en línea:** [Abrir App Jurídica Laboral](https://appjuridicalaborapruebas.netlify.app/#inicio)

---

## 9. Videos de presentación

Registro audiovisual del avance y evolución del proyecto a lo largo de las tres entregas de la asignatura:

- **Entrega 1 (Video):** [Ver Primer Video: Primera Entrega](URL_DEL_VIDEO_ENTREGA_1)
- **Entrega 2 (Video):** [Ver Segundo Video: App jurídica laboral pt2](https://www.youtube.com/watch?v=xkm3KwGPr3c)
- **Entrega 3 (Video):** [Ver Tercer Video: Entrega Final](URL_DEL_VIDEO_ENTREGA_3)

---

## 10. Descripción del proceso, documentación y métrica de contribución

### 10.1. Descripción del proceso

El desarrollo del proyecto se estructuró bajo un enfoque de **cascada con retroalimentación por entregas**, transitando de forma ordenada por análisis del problema, ingeniería de requisitos, diseño, construcción, pruebas informales y despliegue. La evolución organizativa del equipo a través de las tres entregas —incluyendo reuniones presenciales en la primera fase, coordinación remota y prototipado asistido por IA en la segunda, y la consolidación del diseño y producto final en la tercera entrega— se encuentra documentada en detalle en el siguiente archivo:

- **Documento de descripción del proceso:** [Proceso.docx](https://github.com/Ivanmagallona/App-Jur-dica-Laboral/blob/main/Tercera%20Entrega/Proceso.pdf)

### 10.2. Documentación completa

Toda la trazabilidad histórica del proyecto (encuesta de análisis, las tres evoluciones de requisitos, el historial íntegro de *prompts*, capturas comparativas del diseño, resultados de pruebas informales y especificaciones finales en un documento consolidado de más de 54 páginas) puede consultarse en el documento compartido oficial:

- **Documentación integral del proyecto:** [Ver Documentación completa en Google Docs](https://docs.google.com/document/d/1R3ZZ8NRhV5jn4hwPAu6Uwv-68MCgL0dbiPWjk35EVh8/edit?tab=t.0)

### 10.3. Métrica de contribución

A continuación se presenta la distribución de actividades y porcentajes de contribución del equipo:

| No. | Integrante | Actividad | Porcentaje de trabajo |
| :---: | :--- | :--- | :---: |
| 1 | Emilio Leandro González Martín | Introducción y objeto del refinamiento | 12.5% |
| 2 | Elberth Alberto Ek Cetz | Refinamiento de requisitos funcionales | 12.5% |
| 3 | Osvaldo Francisco Solis Medina | Requisitos no funcionales y de negocio | 12.5% |
| 4 | Roberto Quintal Martínez | Historias de usuario y criterios de aceptación | 12.5% |
| 5 | Abraham Isai Caamal Hau | Matriz de priorización | 12.5% |
| 6 | Israel Vázquez Cortazar | Evaluación del diseño – navegación y estructura | 12.5% |
| 7 | Iván Leonardo Magallón Arias | Evolución del diseño – experiencia de usuario y gestión del repositorio | 12.5% |
| 8 | Basilio Medina Mauro | Edición de video y documentación del producto | 12.5% |
| | **Total** | | **100%** |