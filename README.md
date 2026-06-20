# claude-skills

Skills personalizadas para [Claude Code](https://claude.com/claude-code) / Claude Desktop, creadas para el ecosistema **Seismiles Textil** y emprendimientos en general.

Cada skill es un agente experto que se activa automáticamente cuando mencionás temas relacionados, y responde aplicando frameworks concretos en lugar de respuestas genéricas.

## Skills incluidas

### 🛒 `ecommerce-expert`
Agente experto en e-commerce orientado a **Seismiles Textil** (marca argentina de indumentaria urbana). Cubre Mercado Libre, Shopify, email marketing, precificación y psicología de ventas.

Se activa con temas como: Mercado Libre, publicaciones ML, Shopify, tienda online, email marketing, carrito abandonado, checkout, fotos de producto, precios, envíos, reputación, ML Ads, ACOS, Mercado Pago, ofertas, descuentos, Klaviyo, Brevo, newsletters.

**Referencias:** `mercado-libre.md`, `shopify.md`, `email-marketing.md`, `ventas-psicologia.md`, `precificacion-ofertas.md`

### 📣 `marketing-ads-expert`
Agente experto en marketing digital y publicidad **aplicable a cualquier emprendimiento** (e-commerce, SaaS, apps, servicios, infoproductos). Detecta el contexto del negocio desde el `CLAUDE.md` del proyecto activo.

Se activa con temas como: Meta Ads, Facebook/Instagram Ads, TikTok Ads, Google Ads, creativos, hooks, ROAS, CTR, CPM, CPA, segmentación, audiencias, testeo de anuncios, presupuesto, embudos, remarketing, pixel, retargeting, copy publicitario, funnels, lookalikes.

**Referencias:** `meta-ads.md`, `tiktok-ads.md`, `creativos-persuanuncios.md`, `testeo-optimizacion.md`, `embudos-estrategia.md`

## Instalación

### Opción A — Para un proyecto específico
Copiá la carpeta de la skill dentro de `.claude/skills/` en la raíz de tu proyecto:

```bash
# Desde la raíz de tu proyecto
mkdir -p .claude/skills
cp -R /ruta/a/claude-skills/ecommerce-expert .claude/skills/
cp -R /ruta/a/claude-skills/marketing-ads-expert .claude/skills/
```

### Opción B — Disponibles en todos tus proyectos (global)
Copiá las carpetas en tu directorio de skills personal:

```bash
mkdir -p ~/.claude/skills
cp -R /ruta/a/claude-skills/ecommerce-expert ~/.claude/skills/
cp -R /ruta/a/claude-skills/marketing-ads-expert ~/.claude/skills/
```

### Clonando este repo
```bash
git clone https://github.com/seismilesia-create/claude-skills.git
```

Reiniciá Claude Code después de copiar las skills para que las detecte.

## Estructura

```
claude-skills/
├── ecommerce-expert/
│   ├── SKILL.md              # Instrucciones del agente + cuándo se activa
│   └── references/           # Conocimiento detallado por tema
└── marketing-ads-expert/
    ├── SKILL.md
    └── references/
```

Cada `SKILL.md` define el rol del agente y los disparadores de activación. La carpeta `references/` contiene el conocimiento detallado que el agente consulta según el tema de la consulta.

## Cómo funcionan las skills

Las skills de Claude se cargan por su `description` (en el frontmatter de `SKILL.md`). Cuando tu consulta coincide con los temas listados, Claude activa la skill, lee el `SKILL.md` y consulta los archivos de `references/` que correspondan antes de responder.

---

Conocimiento basado en frameworks de las mentorías ThiAlex y PERSUANUNCIOS (Diego Gordillo), sintetizados y adaptados al contexto de los proyectos propios.
