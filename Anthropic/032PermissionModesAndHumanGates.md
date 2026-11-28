---
titulo: Bucle del agente de Claude Code, modos de permisos, configuraciones y human gates
tipo: documento
---

# Bucle del agente de Claude Code, modos de permisos, configuraciones y human gates

## Visión General
En la terminal, **Claude Code** ejecuta el mismo **agent loop** que a nivel de API (llamar a **tools**, recibir resultados y continuar hasta finalizar la tarea), pero añade una capa extra: un sistema de permisos que filtra cada acción del **agent**. Para configurarlo adecuadamente, es necesario entender cómo se ejecuta este ciclo y cómo los distintos **permission modes** equilibran la velocidad frente a la supervisión humana.

## Cómo trabaja Claude Code en una tarea: explorar, planificar y codificar
Al recibir una tarea, **Claude Code** no empieza a escribir código de inmediato, sino que sigue una secuencia de tres fases:

* **Exploration phase (Fase de exploración)** → El **agent** lee archivos, rastrea la lógica relevante y construye una imagen general del **codebase** antes de tocar nada.
* **Plan (Planificación)** → Una vez que comprende el contexto suficiente, crea una descripción estructurada de las ediciones que pretende realizar.
* **Code phase (Fase de codificación)** → Solo después de que el humano revise y apruebe el plan, el **agent** escribe y ejecuta los cambios.

Esta secuencia aporta dos ventajas principales: genera mejores resultados (al hacer menos suposiciones y detectar efectos secundarios antes de editar) y permite que los **permission modes** se integren en el flujo (por ejemplo, el modo **plan** mantiene al **agent** en la fase de exploración bloqueando ediciones y comandos de **shell** hasta recibir autorización).

## Permission modes: aprobaciones, bloqueos y limitaciones
Los **permission modes** controlan la frecuencia con la que **Claude Code** se detiene a pedir confirmación, estableciendo un equilibrio entre velocidad y control según el conocimiento del **codebase** y la reversibilidad de los cambios. Existen varios modos disponibles (**default**, **acceptEdits**, **plan**, **auto**, **dontAsk** y **bypassPermissions**).

En el caso del modo **default**:
* **Auto-aprobaciones** → Solo operaciones de lectura. Pide confirmación antes de casi cualquier edición o comando.
* **Bloqueos (Gates)** → Todas las ediciones de archivos y comandos de **shell** requieren aprobación manual.
* **Limitaciones** → Es seguro pero lento en trabajos de confianza. Constituye la base recomendada para proyectos nuevos o **codebases** desconocidos.

## Dónde vive la configuración y a quién se aplica
Las reglas y configuraciones (**settings**) se ubican en distintos niveles jerárquicos que determinan su alcance:

* **User level (`~/.claude/settings.json`)** → Se aplica a todos los proyectos de la máquina. Ideal para preferencias personales globales, como el modo predeterminado para tareas de exploración.
* **Project level (`.claude/settings.json`, subido al repositorio)** → Se aplica a todo el equipo que clone el repositorio. Sirve para convenciones compartidas, reglas **allow** para herramientas del proyecto y reglas **deny** para rutas intocables.
* **Local project level (`.claude/settings.local.json`)** → Sobrescrituras personales para un único proyecto, ignoradas automáticamente por Git (**git-ignored**).
* **Enterprise level (`managed-settings.json`, definido por administradores)** → No puede ser sobrescrito por usuarios ni archivos de proyecto. Garantiza controles de seguridad en toda la organización (como bloquear la edición de archivos de entorno o comandos específicos de **shell**).

Las reglas **allow** y **deny** se superponen al modo seleccionado, pero una regla **deny** siempre prevalece sobre una **allow** sin importar el modo activo. El control de gobernanza más sólido es una regla **deny** a nivel **enterprise**, ya que ningún desarrollador puede eliminarla y sigue aplicando incluso si se activa un modo **bypass**.

## Dónde debe mirar un humano: ubicación del human gate según el peor escenario
Los **permission modes** y las reglas **deny** definen qué puede hacer el **agent** sin preguntar, pero la decisión de dónde colocar un **human gate** (revisión humana obligatoria antes de ejecutar una acción) depende de una única pregunta: *¿cuál es el peor resultado posible si esta acción se ejecuta sin supervisión?*

De esta evaluación surgen tres criterios de ubicación (aplicables tanto al escribir código como en flujos automatizados, como un **bot** que comenta o bloquea un **pull request**):

* **Dejar pasar acciones reversibles y de bajo riesgo** → Correcciones de formato o ediciones limitadas al directorio de trabajo tienen un coste bajo si fallan. Exigir aprobación manual aquí ralentiza el trabajo innecesariamente; este es el escenario ideal para el modo **acceptEdits**.
* **Bloquear acciones difíciles de deshacer o en rutas sensibles** → Escrituras fuera del directorio de trabajo, comandos destructivos de **shell** o cambios en archivos protegidos o de seguridad tienen un coste muy alto. Una regla **deny** lo bloquea de forma determinista, mientras que los modos **default** o **plan** detienen la ejecución para que un humano decida.
* **Nunca dejar al agent como único filtro en código marcado como sensible** → En estos casos, el trabajo del **agent** es un insumo para la decisión humana, no un reemplazo. Una persona debe revisar el cambio antes de hacer **merge**, sin importar cuán seguro parezca el **agent**.

En última instancia, elegir un **permission mode** (que fija el comportamiento por defecto de la sesión) y colocar un **human gate** (que anula ese comportamiento para una acción de alto coste) son dos caras de la misma moneda.

## Coste, Complejidad y Riesgo
* **Cost (Coste)** → Ejecutar el modo **default** en trabajos de confianza añade latencia por cada confirmación de **tool call**, lo que se acumula en refactorizaciones largas.
* **Complexity (Complejidad)** → Mantener múltiples niveles de archivos de configuración con jerarquía de sobrescritura exige rigor; el equipo debe comprender cómo una regla **deny** a nivel **enterprise** puede anular una regla **allow** a nivel de proyecto.
* **Risk (Riesgo)** → El peligro radica en usar el modo incorrecto para el contexto. Activar un modo **bypass** por impaciencia en una máquina no aislada elimina todas las barreras de seguridad sobre los archivos reales y, a diferencia de otros modos, desactiva también la protección de rutas sensibles (**protected-path guard**).
