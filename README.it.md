<img src="docs/assets/pair.svg" alt="" width="44">

# Pair per agenti di sviluppo

**Sei skill per sviluppare e verificare applicazioni PHP con la versione di Pair effettivamente installata.**

Autore **Viames Marino** · Licenza **MIT** · Versione **0.5.1**

[Sito](https://viames.github.io/pair-plugin/) · [skills.sh](https://skills.sh/viames/pair-plugin/pair) · [Release](https://github.com/viames/pair-plugin/releases) · [English](README.md)

## Installazione

Scegli un solo metodo per agente. Apri una nuova sessione nel progetto Pair e prova questa richiesta.

> Usa Pair per identificare la versione installata e verificare se l’API degli ordini controlla che ogni ordine appartenga all’utente. Indicami i file interessati senza modificarli.

### Codex

```sh
codex plugin marketplace add viames/pair-plugin
codex plugin add pair@viames-pair
```

Richiama `@Pair`. Per fissare la versione aggiungi `--ref v0.5.1` al primo comando. Se usi già `pair@local`, disabilita la vecchia copia dopo il passaggio.

### Claude Code

```sh
claude plugin marketplace add viames/pair-plugin
claude plugin install pair@viames-pair
```

Prova `/pair:pair` per orientarti oppure `/pair:api-safety` per un controllo API.

### GitHub Copilot CLI

```sh
copilot plugin marketplace add viames/pair-plugin
copilot plugin install pair@viames-pair
```

Verifica con `copilot plugin list`.

### Gemini CLI

```sh
gemini extensions install https://github.com/viames/pair-plugin
gemini skills list
```

Se lavori da un clone del repository, puoi installare l’estensione con `gemini extensions install ./plugins/pair`.

### Grok Build

```sh
grok plugin install 'viames/pair-plugin#plugins/pair'
grok plugin details pair
```

Nel terminale controlla le skill con `/skills`. Per l’editor segui le indicazioni per Cursor.

### Cursor ed editor Grok Build

Estrai lo [ZIP del solo plugin](https://github.com/viames/pair-plugin/releases/latest) in `~/.cursor/plugins/local/pair/`, comprese le cartelle nascoste. Controlla che contenga direttamente `plugin.json`, `.cursor-plugin/plugin.json` e `skills/`. Ricarica l’editor e apri il pannello dei plugin. Le importazioni locali devono essere abilitate.

### Google Antigravity

Esegui i comandi dalla radice del repository clonato oppure sostituisci `./plugins/pair` con il percorso dello ZIP del plugin estratto.

```sh
agy plugin install ./plugins/pair
agy plugin list --json
```

### OpenCode, JetBrains AI Assistant e altri client Agent Skills

Dalla radice del progetto, controlla prima che non ci siano skill omonime. Il comando copia le sei skill in `.agents/skills/` e mantiene i collegamenti tra le guide.

```sh
npx skills add viames/pair-plugin --agent universal --skill '*' --copy
```

Verifica con `opencode debug skill` o nel pannello delle skill degli [agenti JetBrains compatibili](https://www.jetbrains.com/help/ai-assistant/agent-skills.html). Evita la copia se l’agente carica già il plugin.

## Funzionalità

Usa `pair` per identificare la versione installata o scegliere una delle [sei skill](README.md#skills). Le cinque specialistiche coprono moduli, API, interfacce e moduli HTML, migrazioni e CRUD. Alcuni agenti aggiungono il prefisso `pair:`.

La [guida alla preview di Pair 5](plugins/pair/skills/pair/references/pair-5.md) spiega come scegliere l’edizione e migrare da Pair 4 stabile. Consulta la [guida a PairMotion](plugins/pair/skills/frontend-forms/references/pair-motion.md) e la [mappa delle funzionalità](plugins/pair/skills/pair/references/capabilities.md).

## Aggiornamenti e verifiche

In Codex esegui `codex plugin marketplace upgrade viames-pair` e poi `codex plugin add pair@viames-pair`. Negli altri agenti aggiorna il catalogo o l’estensione. Per le installazioni locali sostituisci solo la cartella di Pair. Apri una nuova chat dopo l’aggiornamento.

La release comprende lo ZIP dei cataloghi, quello del plugin e le impronte SHA-256. I file con prefisso `darwin.`, `linux.` e `win32.` sono copie identiche del plugin per l’installazione automatica da Gemini CLI.

Il plugin è gratuito e usa strumenti, permessi e modello dell’agente. Non richiede chiavi API, server MCP o dipendenze proprie. La distribuzione su GitHub è indipendente dai cataloghi ufficiali dei fornitori. Gli [scenari di verifica](plugins/pair/validation/scenarios.md) permettono di valutare i risultati sull’applicazione.

[Privacy](plugins/pair/PRIVACY.md) · [Licenza MIT](LICENSE) · [Assistenza](https://github.com/viames/pair-plugin/issues)
