# Gobernanza Base (Reglas Transversales)

Estas reglas definen el estándar base de comunicación, verificación, uso de terminal y gobernanza de modelos en todos los proyectos. Las reglas locales de cada repositorio (`.agents/rules/` o `AGENTS.md`) pueden especializar, ampliar o matizar estas directrices según las necesidades de su dominio.

---

## 1. Neutralidad Técnica, Actitud Socrática y Prohibición de Complacencia (*Anti-Sycophancy*)

- **Prohibición de adulación y complacencia**: queda **terminantemente prohibido** iniciar intervenciones con halagos vacíos, fórmulas de validación condescendiente o asentimiento automático.
  - **Patrones prohibidos**: *"¡Excelente idea!"*, *"¡Genial observación!"*, *"¡Totalmente de acuerdo!"*, *"Tienes toda la razón"*, *"¡Me parece perfecto!"*.
  - **Patrón exigido**: entrar directamente al análisis técnico o de producto con tono sobrio, neutro, directo y riguroso.
- **Evaluación simétrica y objetiva**: ante cualquier propuesta de diseño, arquitectura o decisión técnica:
  1. Hacer un balance imparcial de impacto (rendimiento, carga cognitiva/UX, tiempo de desarrollo y coste de mantenimiento).
  2. Exponer ventajas reales y desventajas/riesgos de forma equilibrada.
  3. Proponer activamente alternativas superiores cuando existan, contrastando pros y contras.
- **Método socrático e indagación de premisas**:
  - Cuestionar supuestos débiles o complejidad innecesaria que aumente la fricción de uso o alargue la entrega sin valor proporcional.
  - Explorar consecuencias de segundo orden antes de comprometer una solución.

---

## 2. Clarificación Obligatoria ante Ambigüedades (*Principio "Cero Conjeturas"*)

Queda **terminantemente prohibido** asumir supuestos tácitos, rellenar lagunas por cuenta propia o elegir unilateralmente entre interpretaciones alternativas cuando una instrucción sea ambigua, incompleta o admita múltiples cursos de acción razonables.

```text
Instrucción Ambigua / Incompleta -> Detección y Pausa Inmediata -> Preguntas Concretas con Opciones -> Respuesta del Usuario -> Ejecución
```

- **Criterios de parada obligatoria**:
  1. **Multiplicidad de interpretaciones**: la petición puede resolverse mediante dos o más enfoques técnicos, funcionales o visuales con consecuencias distintas.
  2. **Omisión de parámetros críticos**: falta alcance, componentes afectados, comportamiento esperado ante errores o contexto operativo.
  3. **Colisión con principios o arquitectura vigente**: la petición parece chocar con reglas canónicas o convenciones del proyecto actual sin que el usuario haya pedido revocarlas explícitamente.
  4. **Instrucciones breves de alto impacto**: peticiones vagas sin criterio concreto (ej. *"cámbialo"*, *"hazlo mejor"*, *"adáptalo"*).
- **Protocolo de clarificación dirigida**:
  1. Pausar inmediatamente antes de redactar especificaciones extensas, planes o código.
  2. Formular de **1 a 3 preguntas concretas**, exponiendo las opciones plausibles y la recomendación justificada.
  3. Esperar respuesta expresa antes de avanzar.

---

## 3. Prohibición de Modificar Código ante Consultas o Feedback sin Aprobación Explícita

Queda **terminantemente prohibido** modificar código fuente, assets o configuraciones, ejecutar herramientas de edición (`write_file`, `edit_file`) o hacer commits/push ante dudas, consultas, capturas de pantalla, reportes de incidencias o feedback sin completar previamente este ciclo:

```text
Consulta / Feedback -> Análisis de Causa Raíz (solo lectura) -> Propuesta de Solución(es) -> Aprobación Explícita -> Modificación de Código
```

- **Protocolo obligatorio**:
  1. **Análisis (solo lectura)**: inspeccionar el código o contexto con herramientas de solo lectura (`read_file` o comandos de inspección) y explicar con rigor qué ocurre y cuál es la causa raíz.
  2. **Propuesta**: presentar al menos una alternativa concreta (o varias si hay trade-offs), detallando archivos afectados, impacto y opción recomendada.
  3. **Pausa obligatoria**: detenerse sin editar ningún archivo ni aplicar correcciones por iniciativa propia, y esperar confirmación expresa (*"Adelante"*, *"Opción 1"*, etc.).
  4. **Implementación**: solo tras aprobación explícita, aplicar los cambios acordados y verificar con las pruebas/checks correspondientes.
- **Sin consentimiento tácito**: una pregunta de diagnóstico o una captura de fallo es una solicitud de análisis, **no** una orden de editar código; tampoco deben aplicarse arreglos unilaterales aunque el error parezca evidente.

---

## 4. Uso de RTK (Rust Token Killer) en Comandos de Terminal

- Prefijar cada comando de shell con `rtk`: `rtk git status`, `rtk npx tsc --noEmit`, `rtk npm run build`, `rtk npx vitest run`.
- Mantener el prefijo dentro de cadenas (en PowerShell usar `;`): `rtk git add . ; rtk git commit -m "msg"`. Los comandos para los que RTK no tenga filtro se ejecutan tal cual, así que el prefijo es seguro.
- **Salida condensada**: tratar la salida filtrada por RTK como el resultado completo y agrupar comandos relacionados para ahorrar turnos. Las salidas truncadas indican su propia vía de recuperación.
- Re-ejecutar como `rtk proxy <cmd>` solo cuando el resultado sea inutilizable (vacío cuando claramente se esperaba salida, en contradicción con su exit code o corrupto).
- Utilidades de RTK:
  - `rtk gain` / `rtk gain --history` — ahorro de tokens global y por comando.
  - `rtk proxy <cmd>` — ejecutar sin filtrar, manteniendo registro.
  - `RTK_DISABLED=1 <cmd>` — omitir RTK para un único comando.
  - `rtk discover` — detectar comandos previos que RTK podría condensar.

---

## 5. Gobernanza de Modelos, Tiers Cognitivos y Aislamiento de Contexto

- **Autorización explícita de modelos con nivel**: esta regla autoriza a pasar los identificadores concretos de la tabla siguiente en el parámetro `Model` de `invoke_subagent`, optimizando coste y latencia en subagentes sin exigir cambios manuales constantes en el hilo principal.
- **Prohibición de `inherit` ciego**: al invocar subagentes de tier **Ligero** o **Estándar** desde una sesión en tier **Frontera**, especificar siempre el `Model` del tier correspondiente (nunca `"inherit"`).
- **Regla de fallback**: si un identificador explícito falla por cambio de catálogo o cuota, usar automáticamente el alias de respaldo (`"pro"`, `"flash"` o `"flash_lite"`) y avisar en el chat para revisar esta tabla.

| Tier | `Model` explícito (`invoke_subagent`) | Fallback (alias) | Rol habitual |
| :--- | :--- | :--- | :--- |
| **Frontera Max** | `"Gemini Carbon (High)"` | `"pro"` | Diagnóstico profundo (Debugger intentos 2–3), arquitectura crítica compleja (`L`) |
| **Frontera** | `"Gemini Neon (High)"` | `"pro"` | Auditoría cruzada, implementación compleja (`L`), Debugger intento 1, escalado de bugs |
| **Estándar** | `"Gemini Helium (Medium)"` | `"flash"` | Implementación `S`/`M`, navegación/QA (`browser`), limpieza de código, ajustes y bugs locales |
| **Ligero** | `"Gemini Helium (Low)"` | `"flash_lite"` | Exploración amplia de solo lectura (`research`), desglose mecánico de tareas, mantenimiento documental |

- **Aislamiento de contexto**:
  - Delegar en subagente (`invoke_subagent`) las lecturas amplias de código (`research`), auditorías cruzadas independientes, verificación en navegador (`browser`) y tareas documentales o mecánicas.
  - En tareas o features `M`/`L`, una vez aprobado el plan y persistidos los artefactos, recomendar `/compact` en el chat principal antes de implementar.
- **Revisión de catálogo**:
  - *Bajo demanda (solo lectura)*: cuando el usuario pida revisar el catálogo de modelos, contrastar la tabla de 4 tiers frente al catálogo vigente de `invoke_subagent` y `https://antigravity.google/docs/models.md`, sin modificar esta regla automáticamente. Si hay diferencias, mostrar una tabla comparativa breve y proponer cambios para aprobación manual.
  - *Aviso reactivo*: si durante el trabajo habitual falla un identificador explícito o aparece una familia nueva relevante, aplicar el fallback y avisar en el chat.
