![Pair for Codex — Six skills. One framework-aware workflow.](https://raw.githubusercontent.com/viames/pair-plugin/main/.github/assets/cover.jpg)

# Plugin Pair per Codex

**Assistenza per applicazioni PHP Pair e sviluppo del framework, basata sulla versione realmente installata.**

Autore **Viames Marino** · Licenza **MIT** · Versione **0.4.0**

[Sito](https://viames.github.io/pair-plugin/) · [skills.sh](https://skills.sh/viames/pair-plugin/pair) · [Release](https://github.com/viames/pair-plugin/releases) · [English](README.md)

## Installazione

```sh
codex plugin marketplace add viames/pair-plugin
codex plugin add pair@viames-pair
```

Apri una nuova chat nel progetto Pair e richiama `@Pair`. Per fissare una versione, aggiungi il marketplace con `--ref v0.4.0`.

Se usi già `pair@local`, dopo aver installato questa distribuzione disabilita la vecchia copia nelle impostazioni dei plugin, per evitare istruzioni duplicate.

## Funzionalità

Usa `pair:pair` quando serve individuare la versione installata o scegliere il flusso di lavoro. Puoi richiamare direttamente le cinque specialistiche per moduli, API, frontend, migrazioni e CRUD.

La revisione fa riferimento a [Pair 4.4.4](https://github.com/viames/pair/releases/tag/4.4.4). La skill frontend comprende PairUI e carica quando serve la [guida a PairMotion](plugins/pair/skills/frontend-forms/references/pair-motion.md). Per gli altri componenti, consulta la [mappa delle funzionalità](plugins/pair/skills/pair/references/capabilities.md).

## Distribuzione e verifiche

Le release comprendono lo ZIP del marketplace, lo ZIP del solo plugin e le impronte SHA-256. Lo ZIP del marketplace può essere estratto e aggiunto con `codex plugin marketplace add /percorso/estratto`.

Il plugin è gratuito, senza server MCP o dipendenze runtime proprie. Usa strumenti, permessi e modello dell'host. I servizi del modello mantengono le proprie condizioni; non viene richiesta una chiave API aggiuntiva dal plugin.

La distribuzione è pubblica su GitHub e installabile tramite marketplace Codex. Gli [scenari comportamentali](plugins/pair/validation/scenarios.md) servono a verificare la scelta della skill e il risultato sull'applicazione.

Per aggiornare: `codex plugin marketplace upgrade viames-pair`, quindi `codex plugin add pair@viames-pair`. Apri una nuova chat dopo l'aggiornamento.

[Privacy](plugins/pair/PRIVACY.md) · [Licenza MIT](LICENSE) · [Assistenza](https://github.com/viames/pair-plugin/issues)
