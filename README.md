# Material Design 3 — Skill para Claude Code

Uma **skill do Claude Code** que constrói interfaces web fiéis ao **Material Design 3 (Material You)** e à atualização **M3 Expressive (2025)** — com tokens exatos, anatomia precisa dos componentes e motion baseado em molas.

> Material é, antes de tudo, **consistência sistemática**: tudo deriva de _tokens_. Esta skill honra esse sistema em vez de aproximá-lo.

## ✨ O que ela entrega

- **Tokens completos** (`assets/m3-tokens.css`): roles de cor + paletas tonais (light/dark), escala tipográfica de 15 roles, escala de shape, 6 níveis de elevação (tom + sombra de 2 camadas), state layers, motion (easing + duração) e **springs do M3 Expressive via CSS `linear()`**.
- **Biblioteca de componentes** (`assets/m3-components.css`): botões (5 tipos), icon buttons, FAB, cards, text fields, chips, switch/checkbox/radio/slider, top app bar, navigation bar/rail/drawer, listas, dialog, bottom/side sheet, menu, tabs, snackbar, tooltip, search, badge, progress, **date/time pickers** e os Expressive (split button, button group, FAB menu, toolbars, carousel).
- **Referências detalhadas** (`material-design-3/references/`): cor, tipografia, shape/elevação/state, motion, componentes, layout adaptativo, uso do `@material/web` oficial e cobertura **multiplataforma**.
- **Fidelidade máxima opcional**: integra os componentes oficiais do Google (`@material/web`) via CDN, tematizados pelos mesmos tokens.

## 🚀 Instalação (Claude Code)

**Opção A — copiar a pasta da skill:**
```bash
cp -r material-design-3 ~/.claude/skills/
```
Skills em `~/.claude/skills/` são descobertas automaticamente. Use com `/material-design-3` ou deixe disparar sozinha ao falar de Material Design.

**Opção B — pacote `.skill`:**
Importe `material-design-3.skill` pela interface de skills da app, ou extraia:
```bash
unzip material-design-3.skill -d ~/.claude/skills/
```

## 🖼️ Exemplos

Em `examples/` (HTML estático autossuficiente). Para ver no navegador:
```bash
cd examples && python3 -m http.server 4190
# abra http://localhost:4190/test.html
```

| Arquivo | Descrição |
|---|---|
| `test.html` | Página de teste **interativa** (tema, dialog, bottom sheet, snackbar, menu, tabs, FAB menu) |
| `app-material-web.html` | Componentes **reais do Google** (`@material/web`) tematizados pelos tokens |
| `app-components.html` | Cobertura completa por categoria + date/time pickers fiéis |
| `index.html` | Galeria (cores, tipografia, botões, controles, cards…) |
| `app-music.html` | App mobile (top app bar, hero, chips, navigation bar) |
| `app-settings.html` | Desktop adaptativo dark com navigation rail |

## 🎨 Re-skin para sua marca

Gere um esquema no [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/) a partir de uma cor-semente, exporte **Web (CSS)** e substitua **apenas** os valores `--md-sys-color-*` em `m3-tokens.css`. Os componentes não mudam.

## 📱 Cobertura multiplataforma

O M3 é **um sistema com várias implementações** — os tokens são iguais entre plataformas. A skill roteia para a biblioteca **atual** de cada uma:

| Plataforma | Use isto (atual) | Status |
|---|---|---|
| Web | `@material/web` + este CSS | atual |
| Android | **Jetpack Compose Material3** | recomendado (MDC-Android Views em manutenção) |
| Flutter | `material` nativo (`useMaterial3`) | atual |
| iOS | **sem lib oficial de M3** → Compose Multiplatform / Flutter | MDC-iOS arquivado (Material 2) |

## 📚 Fontes

`m3.material.io` é um SPA (retorna vazio a fetchers) — esta skill foi construída lendo a **fonte**: repositórios [`material-components`](https://github.com/material-components) (markdown/CSS cru), specs do Compose Material3 e a biblioteca `@material/web`.

## Licença

Use à vontade. Material Design é uma marca/sistema do Google; este repositório é uma implementação independente baseada na especificação pública.

---

🤖 Skill criada com [Claude Code](https://claude.com/claude-code).
