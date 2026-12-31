# erom-marketplace

> Plugins Claude Code et Codex de [Romain Ecarnot](https://github.com/eRom) - agents, skills et MCP servers pour orchestration multi-projets et productivité.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugins-8B5CF6)](https://docs.claude.com/en/docs/claude-code)

---

## Installation Claude Code

Ajoute cette marketplace à ton Claude Code :

```
/plugin marketplace add eRom/erom-marketplace
```

Puis installe le plugin de ton choix :

```
/plugin install erom-caserne@erom-marketplace
```

Pour lister tout ce qui est dispo :

```
/plugin marketplace browse erom-marketplace
```

## Installation Codex

La marketplace Codex vit dans [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json).

Elle expose `caserne`, qui pointe vers le repo `eRom/erom-caserne` (dont le `.codex-plugin/plugin.json`
sert de manifeste côté Codex) :

```json
{
  "name": "caserne",
  "source": {
    "source": "url",
    "url": "https://github.com/eRom/erom-caserne.git"
  }
}
```

Note : côté Codex l'entrée garde le nom court `caserne` (le préfixe `erom-` ne sert qu'à grouper les
plugins dans l'autocomplete Claude Code, où ils côtoient les plugins officiels).

---

## Plugins disponibles

| Plugin | Repo | Skills | Ce qu'il fait |
|---|---|---|---|
| `erom-caserne` | [eRom/erom-caserne](https://github.com/eRom/erom-caserne) | `control`, `inbox`, `network`, `orchestrate`, `relay` | L'agence : identité Linear / Slack / mail via le MCP Caserne, swarm tmux de salariés IA, relais d'idées |
| `erom-devil` | [eRom/erom-devil](https://github.com/eRom/erom-devil) | `spec`, `brain`, `code`, `review` (+ `-swarm`) | Avocats du diable externes (Gemini, GLM, Deepseek, Opus, Kimi) sur specs, brainstorms et changements de code, plus la porte de merge : porte déterministe, grille de stack, vérification contradictoire, verdict GO/NO-GO et rapport persistant |
| `erom-research` | [eRom/erom-research](https://github.com/eRom/erom-research) | `deep-gemini`, `deep-claude`, `deep-grok`, `deep-notebook` | Quatre moteurs de deep research : multi-rounds piloté, moteur natif sans dépendance externe, moteur indépendant asynchrone, référentiel NotebookLM persistant ; rapports centralisés dans `~/.claude/erom-plugin-artefacts/researchs/` |
| `erom-image` | [eRom/erom-image](https://github.com/eRom/erom-image) | `gpt`, `nanobanana`, `filigrane`, `qrcode` | Génération et édition d'images par MCP : texte exact et haute fidélité (OpenAI), volume et icônes (Gemini), puis filigrane image/PDF avant diffusion et QR-Code relu avant écriture |
| `erom-marketing` | [eRom/erom-agence-marketing](https://github.com/eRom/erom-agence-marketing) | `voix`, `draft-content`, `brand-review` | Voix de marque eRom : magasin de voix local (socle + personas institut, perso, business), rédaction qui refuse d'écrire sans la voix, review en six passes avec findings sourcés |
| `erom-gemini` | [eRom/erom-gemini](https://github.com/eRom/erom-gemini) | `transcribe`, `video`, `media`, `doc-to-md` | Les yeux et les oreilles de Claude Code : transcription audio/vidéo, breakdown visuel horodaté, Q&A sur un média, OCR document → markdown, offloadés vers Gemini |
| `erom-insight` | [eRom/erom-agence-insight](https://github.com/eRom/erom-agence-insight) | `harness`, `tool-claude`, `skill-claude`, `github` | Veille sur les repos tiers. `harness` explore les agents CLI concurrents : swarm de lecteurs sur facettes disjointes, réfutation des fausses trouvailles, rapport or/argent/bronze. `tool-claude` tranche l'installation d'un outil qui se branche sur Claude Code : brochure confrontée au code, coût d'installation chiffré, gestes repris mesurés sur le corpus local avant tout patch. `skill-claude` juge une skill ou un plugin tiers avant installation : scanner de sécurité bloquant, puis finalité, mécanisme, véracité, verdict installer / trash / refaire. `github` fait la fiche d'identité d'un repo GitHub sans le cloner : faits de l'API par script, type en liste fermée, santé classée par seuils, verdict, une fiche par repo dans le store. Les quatre acceptent `--auto` : run sans arrêt, dernière ligne `[REPORT] <chemin>` ou `[ABORT] <cause>` |
| `erom-dev-plugin` | [eRom/erom-agence-dev-plugin](https://github.com/eRom/erom-agence-dev-plugin) | `scaffold`, `illustrate`, `release` | Le cycle de vie d'un plugin Claude Code eRom : `scaffold` monte la structure du dépôt sans jamais écraser un fichier existant, `illustrate` dessine sa carte de présentation au fusain depuis l'inventaire réel lu par `claude plugin details` dans une composition dérivée de ce que le plugin résout, `release` publie une version en tenant l'ordre plugin puis marketplace et vérifie la CI |
| `erom-seo` | [eRom/erom-agence-seo](https://github.com/eRom/erom-agence-seo) | `audit`, `strategy`, `build`, `checklist`, `console`, `rapport` | Le cycle SEO/GEO d'un site sans abonnement tiers : `strategy` produit le contrat du site par interview, `audit` en fait le relevé daté de la seule URL jusqu'au code lancé en local, `build` corrige le code une trouvaille par commit, `checklist` tient les quinze cases avant et après la mise en ligne et les jalons J+1 à J+90, `console` lit Search Console et Bing et soumet le sitemap aux deux moteurs avec le ping IndexNow, `rapport` sort le livrable client en HTML autonome et imprimable. Chaque vérification cite mot pour mot la documentation officielle du moteur concerné |
| `erom-vision` | [eRom/erom-agence-vision](https://github.com/eRom/erom-agence-vision) | `gate-vision`, `glimpse-vision` | Des yeux pour Claude. Le gate design avant l'œil de Romain : un juge vision externe évalue les captures d'un rendu UI, une par état d'interaction, contre la grille du profil actif, DS eRom (application dark natif macOS, perso dark-first, institut papier/encre), guidelines Apple (`apple-hig`, app native Mac, iPhone ou iPad), Microsoft (`windows-hig`, app native Windows), GNOME (`gnome-hig`, app Linux en GTK 4 ou libadwaita) ou Google (`android-hig`, app native Android), et rend PASS/FAIL sur 10 critères binaires, chaque échec cité avec la preuve vue dans l'image et une suggestion. C1, C2 et C9 sont éliminatoires. Sans le juge, le gate affiche un bloc d'échec explicite plutôt qu'un PASS silencieux. glimpse-vision fait lire une vidéo (test e2e Playwright, capture macOS) ou une image par elorian/glimpse via OpenRouter et rend un rapport horodaté : chronologie, texte à l'écran, anomalies visuelles |
| `erom-dev-ios-apps` | [eRom/erom-agence-dev-ios-apps](https://github.com/eRom/erom-agence-dev-ios-apps) | `ios-app-intents`, `ios-debugger-agent`, `ios-simulator-browser`, `ios-ettrace-performance`, `ios-memgraph-leaks`, `swiftui-liquid-glass`, `swiftui-performance-audit`, `swiftui-ui-patterns`, `swiftui-view-refactor` | Construire, déboguer et mesurer une app iOS native en SwiftUI, le simulateur sous les yeux : App Intents et App Shortcuts, patterns et refactor de views, Liquid Glass, build et debug sur Simulator via le serveur MCP XcodeBuildMCP embarqué, miroir du Simulator dans le Browser pane de Desktop ou dans Chrome, audit de performance, profils ETTrace et memgraphs de fuites. Skills traduites et adaptées de build-ios-apps (OpenAI, MIT) |
| `erom-dev-macos-apps` | [eRom/erom-agence-dev-macos-apps](https://github.com/eRom/erom-agence-dev-macos-apps) | `swiftui-patterns`, `window-management`, `liquid-glass`, `view-refactor`, `appkit-interop`, `build-run-debug`, `swiftpm-macos`, `test-triage`, `telemetry`, `signing-entitlements`, `packaging-notarization` (+ au slash : `build-and-run-macos-app`, `test-macos-app`, `fix-codesign-error`) | Construire, lancer, tester et livrer une app macOS native en SwiftUI : scenes, windows, Liquid Glass et pont AppKit, build et run via un script `build_and_run.sh` unique, tri des tests et télémétrie `Logger`, signature, entitlements et notarization. Skills traduites et adaptées de build-macos-apps (OpenAI, MIT) |
| `erom-motion-design` | [eRom/erom-tool-motion-design](https://github.com/eRom/erom-tool-motion-design) | `motion-context`, `sonniss-catalog-audio-fx`, `gemini-vocal-generator`, `reverse-animation` | Le complément de HyperFrames et Remotion : références de vidéos décortiquées, images (Seedream, Nanobanana, Pixabay), vidéo (Seedance 2.5, MiniMax H3 via MCP fal), musique (Lyria), bruitages Sonniss posés en pistes audio, voix et dialogues Gemini TTS, et rétro-ingénierie d'une animation front-end depuis une vidéo : Glimpse dit ce qui bouge, une planche-contact mesure durées, stagger et easing |
| `erom-session` | [eRom/erom-agence-session](https://github.com/eRom/erom-agence-session) | `session-whoami`, `session-profile`, `session-handoff`, `session-retro`, `session-end` | Le cycle de vie d'une session d'agent Claude Code : `session-whoami` rend la carte d'identité de la session courante, `session-profile` active ou coupe des plugins pour un seul répertoire par profils prédéfinis avec le LSP du langage détecté, `session-handoff` condense la conversation en document de passation et notifie la session cible, `session-retro` mène la rétrospective d'un chantier depuis ses transcripts lus par l'agent `retro-reader` livré par le plugin, avec écritures validées une à une, `session-end` cartographie la connaissance projet dans `_memory_/` et commite ces seuls fichiers |
| `image-maker` | [eRom/image-generation-mcp](https://github.com/eRom/image-generation-mcp) | `image-artist` | Génération et retouche d'images par MCP local avec sept modèles d'OpenRouter et une seule clé ; la skill choisit le modèle, écrit le prompt qu'il attend et critique le résultat avant de le livrer |
| `video-maker` | [eRom/video-generation-plugin](https://github.com/eRom/video-generation-plugin) | `video-artist` | Génération, retouche et prolongation de vidéos par MCP local avec cinq modèles d'OpenRouter et une seule clé ; la skill choisit le mode et le modèle, écrit le prompt qu'il attend et critique le résultat avant de le livrer |

Installation :

```
/plugin install erom-devil@erom-marketplace
```

Invocation : `/erom-devil:code`, `/erom-research:deep-gemini`, `/erom-caserne:inbox`, `/erom-image:gpt`, `/erom-gemini:transcribe`.

## Convention de nommage

Actée le 2026-07-30, appliquée aux quatre plugins :

1. **Le repo GitHub, le plugin et son namespace portent le même nom** : `erom-<domaine>`. Aucun mapping
   à retenir entre ce qu'on installe, ce qu'on invoque et l'endroit où le code vit.
2. **La skill ne répète jamais le domaine** : elle nomme le moteur ou l'action (`agy`, `gpt`, `inbox`,
   `brain-swarm`), le namespace portant déjà le contexte. D'où `/erom-devil:brain-swarm` et non
   `/devil:devil-brain-swarm`.
3. **« agence » est réservé au réseau d'agents caserne**, jamais utilisé comme préfixe technique.

Les dossiers locaux de développement (`~/dev/erom-agence-*`) gardent leurs anciens noms : ils ne sont
visibles de personne d'autre, et les renommer casserait terminaux et scripts pour rien.

---

## Ajouter un nouveau plugin à la marketplace Claude

1. Crée/prépare ton plugin dans son propre repo GitHub (doit contenir idéalement `.claude-plugin/plugin.json` à la racine, sinon laisse `strict: false` dans l'entrée marketplace).
2. Ajoute une entrée dans [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) :

```json
{
  "name": "mon-plugin",
  "source": {
    "source": "github",
    "repo": "eRom/mon-plugin"
  },
  "description": "Description courte du plugin.",
  "version": "0.1.0",
  "license": "MIT",
  "category": "productivity",
  "keywords": ["tag1", "tag2"],
  "strict": false
}
```

3. Commit, push, et les utilisateurs qui ont déjà ajouté la marketplace peuvent rafraîchir avec :

```
/plugin marketplace update erom-marketplace
```

### Sources supportées

- **GitHub** : `{ "source": "github", "repo": "user/repo", "ref"?: "v1.0.0" }`
- **Git URL** : `{ "source": "url", "url": "https://gitlab.com/…/plugin.git" }`
- **Git sous-dossier** : `{ "source": "git-subdir", "url": "…", "path": "tools/plugin" }`
- **npm** : `{ "source": "npm", "package": "@scope/plugin" }`
- **Chemin local** (dev uniquement) : `"source": "./plugins/mon-plugin"`

### Mode strict Claude

- `strict: true` (défaut) - l'entrée marketplace ne sert qu'à pointer vers le plugin ; les métadonnées viennent de son `.claude-plugin/plugin.json`.
- `strict: false` - l'entrée marketplace est auto-suffisante (utile tant que le repo plugin n'a pas encore son `plugin.json`).

## Ajouter un nouveau plugin à la marketplace Codex

Ajoute une entrée dans [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json) :

```json
{
  "name": "mon-plugin",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/eRom/mon-repo.git",
    "path": "mon-codex-plugin"
  },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Coding"
}
```

Le plugin cible doit contenir `.codex-plugin/plugin.json`.

---

## Roadmap

- [ ] Ajouter `plugin.json` dans chaque repo plugin et passer `strict: true`.
- [ ] Publier un workflow CI pour valider `marketplace.json` à chaque PR.
- [ ] Ajouter des captures d'écran / démos pour chaque plugin.
- [ ] Ajouter les plugins complémentaires (`trinity-lifeos-agent`, `ccc-system`, …).

---

## Contribution

Les PR sont les bienvenues. Voir [CONTRIBUTING.md](./CONTRIBUTING.md) pour le protocole.

## Licence

[MIT](./LICENSE) © 2026 Romain Ecarnot
