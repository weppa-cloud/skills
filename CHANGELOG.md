# Cambios

## 0.3.19

- La ficha del plugin (README y descripción) pasa a inglés, con una sección en español, y declara qué
  conecta y qué envía. El árbol ya no lleva el archivo `VERSION`: la versión está en
  `.claude-plugin/plugin.json`. En la skill, el ejemplo de `psql` usa `<usuario>` y `<base>` y nombra
  las variables del contenedor sin `$`; sigue en solo lectura.

## 0.3.9

- Empaquetado: ícono declarado en Codex y Cursor, y el cuadrado de la marca sin esquinas transparentes. La skill no cambia.

## 0.2.0

- El MCP de Weppa (`https://mcp.weppa.co/mcp`) se conecta por OAuth: el plugin ya no lleva el encabezado
  `Authorization` ni lee una variable de entorno con un token. Si tenías configurado `weppa` con una
  clave, quítalo y vuelve a instalar el plugin.
- Instalación como la de Cloudflare: plugin para Claude Code, y `npx skills` + MCP para los demás.
- `.claude-plugin/plugin.json` lleva el digest de la skill, el mismo con que el MCP sirve
  `skill://use-weppa/SKILL.md`.

## 0.1.0

- Primera versión pública de la skill `use-weppa`.
- Plugin para Claude Code, Codex y Cursor con el MCP de Weppa (`https://mcp.weppa.co/mcp`).
- El token se leía de una variable de entorno.
- Lista pública de los flujos certificados en `evals/scenarios.md`.
