# mi-gobernanza-base

Plugin global para **Google Antigravity** con reglas transversales de comunicación, verificación, uso de terminal y gobernanza de modelos, junto con la skill `discuss` para debate técnico y de producto previo a la especificación o implementación.

Está diseñado para aplicar por defecto en todos los proyectos sin acoplarse a un dominio o stack concreto: las reglas locales de cada repositorio (`.agents/rules/` o `AGENTS.md`) pueden especializar, ampliar o matizar estas directrices.

## Contenido incluido

```text
mi-gobernanza-base/
├── plugin.json
├── LICENSE
├── README.md
├── rules/
│   └── AGENTS.md
└── skills/
    └── discuss/
        └── SKILL.md
```

### Reglas (`rules/AGENTS.md`)

1. **Neutralidad técnica, actitud socrática y *anti-sycophancy***: prohíbe halagos vacíos o complacencia automática; exige análisis simétrico de pros/contras, alternativas y cuestionamiento de premisas.
2. **Clarificación obligatoria (*Principio "Cero Conjeturas"*)**: obliga a detenerse y formular de 1 a 3 preguntas concretas con opciones antes de asumir supuestos ante instrucciones ambiguas o incompletas.
3. **Sin modificaciones de código sin aprobación ante consultas o feedback**: impone el ciclo *Análisis en solo lectura → Propuesta → Aprobación explícita → Implementación*.
4. **Uso de `rtk` (Rust Token Killer) en terminal**: prefija comandos de shell con `rtk` (sintaxis PowerShell `;`) para condensar salidas y reducir consumo de tokens.
5. **Gobernanza de modelos, tiers cognitivos y aislamiento de contexto**: define una tabla de 4 tiers para `invoke_subagent`, prohíbe el `inherit` ciego hacia subagentes ligeros/estándar, contempla fallbacks por alias y recomienda aislar tareas ruidosas o de lectura amplia.

### Skills (`skills/`)

- **`discuss`** (`skills/discuss/SKILL.md`): activa un *sparring partner* técnico y de producto en modo **estrictamente solo lectura** (Fase 0) para retar ideas, aplicar 4 filtros transversales y cerrar con un *Briefing de Concepción* listo para especificar o implementar.

## Instalación en Antigravity

Clona el repositorio directamente en el directorio global de plugins de Antigravity:

**Windows (PowerShell):**

```powershell
git clone https://github.com/FerxManza/mi-gobernanza-base.git "$env:USERPROFILE\.gemini\config\plugins\mi-gobernanza-base"
```

**macOS / Linux:**

```bash
git clone https://github.com/FerxManza/mi-gobernanza-base.git ~/.gemini/config/plugins/mi-gobernanza-base
```

El plugin no declara `"disabled": true`, por lo que se activa automáticamente para todos los proyectos.

## Actualización

```bash
git -C ~/.gemini/config/plugins/mi-gobernanza-base pull
```

En Windows PowerShell:

```powershell
git -C "$env:USERPROFILE\.gemini\config\plugins\mi-gobernanza-base" pull
```

## Activar o desactivar temporalmente

Puedes encender o apagar el plugin en caliente desde el panel **Plugins / Customizations** de Antigravity (enlace directo interno: `customization://mi-gobernanza-base`), sin necesidad de borrar ni editar archivos de configuración.

## Skills comunitarias complementarias

Este repositorio no redistribuye (*vendor*) skills de terceros. Si deseas complementar el plugin con utilidades comunitarias instaladas desde sus repositorios oficiales:

```bash
npx skills add vercel-labs/skills --skill find-skills
npx skills add anthropics/skills --skill skill-creator
```

## Licencia

Distribuido bajo licencia **Apache-2.0**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
