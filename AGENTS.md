# AGENTS.md — Amanhã Tem Prova

Static study platform for **Lara** (15, high school) and **Liz** (9, elementary). Pure HTML/CSS/JS, **no build step**, no tests, no lint/typecheck.

## Commands

No package scripts, no dev server. The only operation is committing to `master` — GitHub Pages auto-deploys via `.github/workflows/deploy.yml`.

## Architecture

```
index.html              → Landing → Lara/ or Liz/
Lara/index.html         → Subject list (Matemática, Física, Biologia, Português, Literatura)
Lara/{Materia}/         → Subject index → topic leaf pages
Liz/index.html          → Subject list (Matemática, História, Geografia, Português, Ciências)
Liz/{Materia}/          → Subject index → topic leaf pages
template/               → Gen 2 topic page template
```

- **Nav depth**: root → {Lara|Liz}/ → subject/ → topic/index.html
- All pages `lang="pt-BR"`, relative paths only.

## Two Page Generations

| Gen | Location | Style | Font |
|-----|----------|-------|------|
| 1 (old) | Most Lara/Liz pages | Inline `<style>`, dark gradient `#0f172a→#1e293b`, glassmorphism | Nunito |
| 2 (new) | Most topic pages | `assets/css/base.css` + `components.css`, `assets/js/app.js` (ES module), BEM `ds-*`, ARIA, skip links | Inter |

Gen 1 accent: Lara purple `#6366f1`, Liz pink `#f472b6`.

### Known legacy exceptions (do not "fix" silently)

- `Lara/Biologia/nucleo_fotossintese_respiracao/` — custom `assets/js/app.js` paired with a **different schema**: `questions[]`, `alternativas[].id`, correct letter in `q.correta`. Edit JS and JSON together; the template schema does not apply here.
- `Liz/geografia/mapas_regioes/` and `Liz/historia/pre_historia/` — legacy embedded banks (`quizData` / `allQuestions`, correct answer as an index in `correct`). Keep their `script.js` format when adding questions.
- Older Gen 2 pages (`fungos_algas_protozoarios`, `cinematica_vetores`, `nucleo_fotossintese_respiracao`) keep pre-template nav markup, but the back link must still point to `../index.html`.

## Topic Page Features (Gen 2)

Each Gen 2 topic page has 3 sections toggled by JS hash routing (`assets/js/app.js`):

```
section#resumo    → visible by default (study content)
section#quiz      → hidden by default, activated via JS
section#simulado  → hidden by default, activated via JS
```

### Resumo (study content)

- Sections with `.ds-study-block` for each subtopic
- `.ds-highlight.ds-highlight--formula` for key formulas/concepts
- `<details class="ds-collapsible">` for "Erros comuns & pegadinhas"
- Checklist + final tip at the end

### Quiz

- Loads questions from `data/questions.json` via `fetch()`
- Shuffles and picks **20 random questions**
- **Alternatives shuffled** on every page load — correct answer position varies each time
- Multiple choice; shows correct/incorrect + explanation after each answer
- Results screen with per-subject performance breakdown

### Simulado

- 45-minute countdown timer with pause/resume
- **10 questions** (shuffled order + shuffled alternatives on every page load) — simula uma prova real
- Question navigator bar (numbered buttons)
- Free navigation between questions; **progress survives page reload** (answers, current question and remaining time are restored)
- Results with per-subject breakdown, auto-finish when timer hits 0

**Como a retomada funciona**: o simulado persiste uma `seed` determinística (PRNG mulberry32) em `localStorage`, junto com a lista de IDs das questões sorteadas. Ao recarregar, `startExam({ resume: true })` reconstrói exatamente o mesmo simulado (mesma ordem, mesmas letras de alternativa) e reaplica as respostas. Se o banco de questões tiver mudado, a retomada é descartada e um simulado novo começa.

**Chave de armazenamento por topic**: `localStorage` usa a chave `ds_exam_progress:<path normalizado>` — simulados de topics diferentes não se misturam. O path é normalizado (`/topic/index.html` → `/topic/`), então as duas formas de acessar a mesma página compartilham o mesmo progresso. Nunca use a chave global `ds_exam_progress`.

**Important**: Quiz/Simulado will not work when opened via `file://` protocol (CORS). The app shows a dev warning. Use a local HTTP server or GitHub Pages.

### `data/questions.json` format

```json
{
  "serie": "...",
  "disciplina": "...",
  "assuntos": ["..."],
  "questoes": [
    {
      "id": 1,
      "assunto": "subtopic name",
      "enunciado": "question text",
      "alternativas": [
        { "letra": "A", "texto": "option A", "correta": false },
        { "letra": "B", "texto": "option B", "correta": true }
      ],
      "explicacao": "explanation text"
    }
  ]
}
```

## ⚠️ MUST: Always Use the Template

**Every new topic page MUST start from `template/`.** This is the only source of truth for new content.

```
template/
├── index.html              → Copy as topic/index.html, then replace content
├── assets/
│   ├── css/base.css        → Copy as topic/assets/css/base.css
│   ├── css/components.css  → Copy as topic/assets/css/components.css
│   └── js/app.js           → Copy as topic/assets/js/app.js (Gen 2) OR
│                              replace with custom script.js (Liz Gen 1)
├── data/
│   └── questions.json      → Copy as topic/data/questions.json, replace questions
├── prompt.md               → Copy as topic/prompt.md, fill placeholders
└── .claude/                → Copy as topic/.claude/
```

Steps:
1. `mkdir -p student/subject/topic_name/assets/css student/subject/topic_name/assets/js student/subject/topic_name/data`
2. Copy `template/index.html` → `topic/index.html`
3. Copy `template/assets/css/base.css` → `topic/assets/css/base.css`
4. Copy `template/assets/css/components.css` → `topic/assets/css/components.css`
5. Copy `template/assets/js/app.js` → `topic/assets/js/app.js` (Lara Gen 2 topics)
6. Copy `template/data/questions.json` → `topic/data/questions.json`, replace with **30+ questions** (minimum 30 to ensure variety when shuffling 20)
7. Copy `template/prompt.md` → `topic/prompt.md`, fill `[PLACEHOLDERS]`
8. Copy `template/.claude/` → `topic/.claude/` (dev tooling config, gitignored)
9. Create `topic/.gitignore`:
   ```
   /prompt.md
   /.claude
   ```
10. **Update parent index page**: fix "X assunto(s) disponível(is)" count (the number must equal the amount of topic directories) and add topic link card
11. **Verify relative paths**: back button in topic page → `../index.html` (subject index), assets at `assets/css/*`

## Adding a New Subject

1. `mkdir -p {Lara|Liz}/NovaMateria`
2. Create `NovaMateria/index.html` from an existing subject index of the same student (Lara: `Lara/Biologia/index.html`, purple `#6366f1`; Liz: `Liz/Ciencias/index.html`, pink `#f472b6`): inline-style header with subject badge, `topics-grid`, back link `../index.html`, icon in the badge.
3. Add the subject card to `{Lara|Liz}/index.html` (icon + "N assunto(s) disponível(is)").
4. Create the topics inside it following the template workflow above.

### Liz Variation

For Liz topic pages (Gen 1, child-friendly), **still start from the template** — then adapt:
- `index.html`: replace with Liz inline-style tab-nav pattern (Nunito, dark gradient, glassmorphism, 4 tabs: Resumo/Quiz/Simulado/Jogo)
- `assets/css/`: remove; all styles go inline in `index.html` or a single `styles.css`
- `assets/js/app.js`: replace with custom `script.js` (questions embedded, no external JSON, includes game section)
- `data/questions.json`: remove; embed questions directly in `script.js`
- Keep `prompt.md`, `.claude/`, `.gitignore` from template

**Quiz behavior**: Questions appear one at a time. User clicks an answer → immediate feedback shows (correct/incorrect + explanation) before advancing. Progress indicator shows current question. After last question, results screen appears. **20 questions, shuffled order + shuffled alternatives** on every load. See `script.js` → `responderQuiz()` / `proximaQuestaoQuiz()`.

**Simulado behavior**: All **10 questions** shown at once with "Finalizar" button. **Shuffled order + shuffled alternatives** on every load. No immediate feedback — results appear after submission. See `finalizarSimulado()`.

**Jogo behavior**: Timed-response game. Random multiplication questions with score, streak counter, and points system. See `responderJogo()`.

## Deployment

Push to `master` → GitHub Actions (`.github/workflows/deploy.yml`) deploys to Pages. Commit directly to `master`.

## .gitignore (root)

Ignores `site/`, `opencode.json`, `prompt.md`. Topic `.gitignore` adds `/.claude`.
