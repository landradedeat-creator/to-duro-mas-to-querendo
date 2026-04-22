# TO DURO, MAS TO QUERENDO

## Planos de Estudo Interativos para Ferramentas de IA

### Missão

Ensinar pessoas não técnicas a usar ferramentas de IA de forma organizada para ganhar dinheiro e transformar seu trabalho e sua vida.

---

### Estrutura do projeto

Cada ferramenta tem sua própria página HTML auto-contida:

- `index.html` → Claude Code (finalizada — não modificar)
- `supabase.html`, `lovable.html`, `notebooklm.html`, `manus.html` → a criar

### Como criar uma nova página

Use o comando `/nova-pagina` no Claude Code. Ele vai pedir somente o conteúdo.
Leia este arquivo + `_template.html` para entender o padrão antes de gerar qualquer coisa.

---

### Estrutura de cada página

- **5 fases** de aprendizado (temas adaptados à ferramenta)
- **4 lições** por fase (20 lições totais)
- **3 recursos** por lição: mix de texto (📄) e vídeo (▶)
- Fases se desbloqueiam progressivamente ao completar a anterior
- Progresso salvo em `localStorage` com chave única por ferramenta

### Nomenclatura de arquivos

- Sempre lowercase sem espaços: `supabase.html`, `notebooklm.html`
- `STORAGE_KEY` no JS: `'cc_[toolname]_v1'` — ex: `'cc_supabase_v1'`

### Tags de lição

- `Conceito` → classe `tag-concept`
- `Prática` → classe `tag-prática`
- `Avançado` → classe `tag-avançado`

### Ícones de fase (padrão sugerido, adapte se necessário)

Fase 1: 🧭 · Fase 2: 🚀 · Fase 3: 🗂️ · Fase 4: 🔄 · Fase 5: ⚡

---

### Design System (igual em todas as páginas)

- **Fundo:** `#0e0f11`
- **Surface:** `#16181c` / `#1c1f25`
- **Texto:** `#e8eaf0` / `#9ca3af`
- **Fontes:** `Syne` (títulos) + `DM Mono` (mono/labels/código)
- **Border:** `#2a2d35` / `#3a3e4a`

### Sistema de cores por ferramenta

As variáveis `--accent-1/2/3` e seus derivados (dim, glow, 30, 20, etc.) são os únicos valores
que mudam entre páginas. Todos estão agrupados no topo do `<style>` no `_template.html`.


| Ferramenta  | --accent-1 (primária) | rgb(r,g,b) | --accent-2 (secundária) | --accent-3 (terciária) |
| ----------- | --------------------- | ---------- | ----------------------- | ---------------------- |
| Claude Code | `#14b8a6` teal        | 20,184,166 | `#8b5cf6` roxo          | `#f59e0b` âmbar        |
| Supabase    | `#3ecf8e` verde       | 62,207,142 | `#3b82f6` azul          | `#f59e0b` âmbar        |
| Lovable     | `#f43f5e` rosa        | 244,63,94  | `#8b5cf6` roxo          | `#fb923c` coral        |
| NotebookLM  | `#3b82f6` azul        | 59,130,246 | `#6366f1` índigo        | `#06b6d4` ciano        |
| Manus       | `#f97316` laranja     | 249,115,22 | `#eab308` amarelo       | `#ef4444` vermelho     |


> A coluna `rgb(r,g,b)` é necessária para calcular os derivados rgba no template.
> Exemplo Supabase: `--accent-1-dim: rgba(62,207,142,0.12);`

---

### Referência de arquivos

- `_template.html` — base para todas as novas páginas
- `index.html` — exemplo de página finalizada (Claude Code)
- `.claude/skills/nova-pagina.md` — skill para criação de novas páginas

