# CLAUDE.md

**Quick-start guide for Claude Code - Complete details in linked docs**

---

## Project Overview

bwc-studio-template — template de démarrage réutilisable pour les nouveaux
projets BWC Studio (Pierre Candille). Clone ce repo comme point de départ
pour chaque nouveau produit SaaS plutôt que de repartir de zéro.

**Tech Stack**: React + Vite + TypeScript, Supabase (backend/DB/auth),
Stripe, Playwright (E2E), bun (package manager) — adapte selon le projet

**Inclus dans `.claude/` (depuis ECC — github.com/affaan-m/ECC) :**
- `.claude/agents/` — 72 subagents spécialisés (review, sécurité, architecture...)
- `.claude/skills/` — 328 skills réutilisables (TDD, API design, patterns par stack...)
- `.claude/commands/` — 99 commandes
- `.claude/hooks-available/` — hooks ECC (auto-exec), **désactivés par défaut**.
  Voir `.claude/hooks-available/hooks.json` et `docs/ECC-security-guide.md`
  avant de les activer : ils s'exécutent automatiquement sur chaque action
  (Bash, Write, Edit, début/fin de session). Pour activer un hook précis,
  copie son entrée dans un `.claude/settings.json` plutôt que tout le fichier.
- `docs/ECC-README.md`, `docs/ECC-shortform-guide.md`, `docs/ECC-security-guide.md`
  — doc de référence ECC complète

**Skill `watch` (depuis claude-video — github.com/bradautomates/claude-video, MIT) :**
- `.claude/skills/watch/` — donne à Claude la capacité de "regarder" une vidéo
  (URL YouTube/TikTok/Vimeo ou fichier local) : téléchargement, extraction de
  frames, transcription, puis analyse par Claude. Invoquer via le skill `watch`.
- Deux moteurs : `gemini` (recommandé, nécessite une clé `GEMINI_API_KEY`
  gratuite sur https://aistudio.google.com/apikey) ou `local` (ffmpeg +
  yt-dlp + WhisperX/Groq/OpenAI en fallback, 100% local si besoin).
- Prérequis machine : Python 3.10+, ffmpeg/ffprobe, yt-dlp. Premier appel =
  setup interactif (`scripts/setup.py`) qui demande le moteur à utiliser.
- Un hook `SessionStart` (`.claude/hooks-active/scripts/watch/check-setup.sh`,
  lecture seule, toujours exit 0) avertit si Python/la config manque, sans
  jamais bloquer la session.
- Ne génère PAS de skill permanent à partir d'une vidéo automatiquement —
  c'est un outil d'analyse ponctuelle (malgré ce que certaines vidéos TikTok
  en disent).

**Skills `superpowers` (depuis obra/superpowers — github.com/obra/superpowers,
MIT, Jesse Vincent) :**
- 15 skills copiés individuellement dans `.claude/skills/` : `brainstorming`,
  `writing-plans`, `executing-plans`, `test-driven-development`,
  `systematic-debugging`, `using-superpowers`, `writing-skills`,
  `subagent-driven-development`, `dispatching-parallel-agents`,
  `using-git-worktrees`, `finishing-a-development-branch`,
  `requesting-code-review`, `receiving-code-review`,
  `verification-before-completion`, `diagnosing-superpowers`.
- Bibliothèque de méthodes de travail (pas de stack technique précise) :
  comment planifier, TDD, déboguer systématiquement, faire des code reviews,
  dispatcher des agents en parallèle, etc. Complète les skills ECC existants
  plutôt que de les remplacer (noms distincts, pas de conflit de fichiers).
- Un hook `SessionStart` (`.claude/hooks-active/scripts/superpowers/session-start`,
  lecture seule, injecte juste le contenu du skill `using-superpowers` en
  contexte, toujours exit 0) est présent mais **n'est garanti de fonctionner
  qu'avec une vraie installation plugin** (`/plugin marketplace add
  obra/superpowers-marketplace`) : copié en skill de projet brut comme ici,
  il peut ne pas injecter le contexte automatiquement au démarrage (variable
  `CLAUDE_PLUGIN_ROOT` absente). Les 15 skills restent utilisables normalement
  via l'outil Skill, avec ou sans ce hook.

**Skills vidéo/son `lemo-opuscar`, `earshot`, `real-sound` (montage vidéo) :**
- `.claude/skills/lemo-opuscar/` (github.com/lemomo-ai/lemo-opuscar) — fait un
  film/clip/promo entièrement en code, dans un style de la bibliothèque
  (aquarelle, ukiyo-e, satellite briefing, etc.). Au premier usage, le skill
  clone lui-même la bibliothèque complète (~250 Mo) dans `~/lemo-opuscar` via
  `scripts/setup.sh` — rien à installer à l'avance, mais prévoir Node, ffmpeg
  et Python sur la machine. **Licence mixte** : le code est MIT, mais les
  guides/`.md` (dont le skill lui-même) sont en **CC BY-NC 4.0** — usage
  commercial du contenu des guides tel quel interdit sans licence payante
  (contact LemoLab). Point important : la licence accorde explicitement la
  permission de lire/suivre/adapter ces guides **pour produire tes propres
  films, y compris commerciaux** (promos BWC Studio incluses) — seule la
  revente/redistribution des guides eux-mêmes est restreinte. Les films que
  tu produis avec sont à toi, sans mention obligatoire.
- `.claude/skills/earshot/` et `.claude/skills/real-sound/`
  (github.com/Leonxlnx/earshot, MIT) — banque de 250+ effets sonores générés
  à la demande (UI, foley, ambiances, impacts) + sourcing de son réel
  licencié pour l'habillage sonore de films générés en code. Nécessite
  Python 3.10+ et `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`
  pour que le moteur fonctionne réellement — le skill seul ne suffit pas
  sans cette installation.

**Skill `security-audit` (depuis cloudflare/security-audit-skill — github.com/cloudflare/security-audit-skill, MIT, Cloudflare) :**
- `.claude/skills/security-audit/` — audit de sécurité source-first en 6 phases
  (recon, chasse aux vulnérabilités par sous-agents, vérification indépendante,
  rapport `findings.json` validé). Fichiers compagnons par type de cible
  (web/auth, cloud, supply chain, IA/LLM, client-side...). Deux validateurs JS
  sans dépendance (`validate-findings.cjs`, `validate-coverage-ledger.cjs`,
  Node.js requis) — lus : pas de réseau ni d'exécution externe.
- Mode **guidance** par défaut (questions/revues ciblées, aucun fichier créé) ;
  le mode **audit complet** ne démarre que sur demande explicite ("fais un audit
  de sécurité", "/security-audit"). Rapports écrits hors du repo, par défaut dans
  `~/security-audit-skill/<repo>/run-<N>`.
- Coûteux en tokens (sous-agents en parallèle) : à lancer avant une mise en prod
  (VIGLA, Conversa...) plutôt qu'à chaque session. Le code cible n'est exécuté
  que dans un sandbox OS sans réseau — sinon la skill ne l'exécute pas.
- Lecture seule vis-à-vis du code audité : ne modifie aucune feature
  (cohérent avec NO FEATURE DECONSTRUCTION) ; les correctifs restent à valider.

**Skills `ponytail` (depuis DietrichGebert/ponytail, MIT) :**
- `.claude/skills/ponytail*` (6 skills : `ponytail`, `-review`, `-audit`, `-debt`, `-gain`, `-help`) —
  mode « dev senior paresseux » : le moins de code neuf possible, réutiliser l'existant.
  Invoquer via `/ponytail`, `/ponytail-review` avant merge, `/ponytail-audit`.
- Copiés **sans les hooks** du plugin (activation permanente, bandeau de stats) : ils
  s'exécutent à chaque prompt, donc non câblés ici. Pour l'activation permanente, dans ton
  Claude Code : `/plugin marketplace add DietrichGebert/ponytail` puis
  `/plugin install ponytail@ponytail`.
- Gains annoncés par le dépôt (−45 à −54 % de code) non confirmés tels quels par un test
  indépendant (JetBrains : −15 % de code, −10 % de coût) : à prendre comme ordre de grandeur bas.

**Skill `unslop` (depuis heydamir/unslop, Damir Sokolovsky — CC BY 4.0) :**
- `.claude/skills/unslop/` — audite une UI « vibecodée » et la redessine en 9 passes.
  Scripts locaux uniquement (Playwright, ffmpeg, serveur 127.0.0.1), lus : pas d'appel externe.
- **Attribution obligatoire** (CC BY 4.0) : crédit Damir Sokolovsky (@heydamir) + lien
  https://github.com/heydamir/unslop dans toute copie ou adaptation. `LICENSE` conservé dans le dossier.
- ⚠️ **Redessine l'interface** : réservé aux NOUVEAUX projets issus du template. Sur une app
  live (VIGLA...), jamais sans clause « DO NOT MODIFY » (NO FEATURE DECONSTRUCTION).
- Génération d'images via outil tiers = payante : à valider avant chaque usage.

**Skill `claude-code-setup` (Anthropic, Apache-2.0) :**
- `.claude/skills/claude-automation-recommender/` — analyse le code et recommande hooks,
  subagents, skills, MCP. **Lecture seule** : ne crée ni ne modifie aucun fichier.
  Utile au démarrage d'un nouveau projet issu du template. Plugin officiel équivalent :
  `/plugin install claude-code-setup@claude-plugins-official`.

**Plugin `egm` — Elephant-Goldfish Model (Google, Apache-2.0) — NON copié, à installer côté client :**
- Plugin de spec/revue : un agent rédige la spec avant le code, des sous-agents sans contexte
  la critiquent (skills `egm-draft`, `egm-review`, `egm-review-loop`...). Ne fonctionne
  qu'en plugin complet (agents + skills liés) : copier `skills/` seul le casse.
- Dans ton Claude Code (pas faisable depuis une session distante) :
  `/plugin marketplace add google/elephant-goldfish-model` puis `/plugin install egm@egm`.
- Coûteux en tokens (revues par sous-agents) : à réserver aux grosses fonctionnalités, avant de coder.
- Non retenu : Agent-Reach (installation par script distant exécuté par l'agent).

---

## Session Start Protocol ⚡

**MANDATORY** at start of each session:

```bash
# Load essential docs (~800 tokens - 2 min read)
✓ .claude/COMMON_MISTAKES.md      # ⚠️ CRITICAL - Read FIRST
✓ .claude/QUICK_START.md          # Essential commands
✓ .claude/ARCHITECTURE_MAP.md     # File locations
```

**At task completion:**
- Create completion doc in `.claude/completions/YYYY-MM-DD-task-name.md`
- Move session file to `.claude/sessions/archive/` (if created)

**⚠️ NEVER auto-load:**
- Files in `.claude/completions/` (0 token cost)
- Files in `.claude/sessions/` (0 token cost)
- Files in `docs/archive/` (0 token cost)

---

## Quick Start Commands

```bash
# Add your common commands here
```

---

**Last Updated**: 2026-12-02
**Optimized with**: [Claude Token Optimizer](https://github.com/nadimtuhin/claude-token-optimizer)
