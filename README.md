# roomve-plugins

Marketplace di plugin per Claude della suite Roomve. Oggi contiene un plugin: **roomve-mcp**.

*Claude plugin marketplace of the Roomve suite. One plugin today, `roomve-mcp`: the connector to Roomve MCP, part of
Roomve Workspace (the projects with their files, tasks, wiki and releases; image generation with Gemini), and the
skills to use it.*

## roomve-mcp

| Parte | Che cosa fa |
|---|---|
| Connettore `roomve` | Il server MCP di Roomve Workspace, `https://workspace.roomve.it/mcp`: i progetti, immagini con Gemini, uno spazio temporaneo per account (i file si cancellano dopo qualche giorno) |
| Skill `roomve-mcp` | Come funzionano lo spazio temporaneo e i file, e che cosa fare a ogni errore |
| Skill `roomve-images` | Parametri validi per ogni modello, riferimenti, sfondo trasparente, prompt, come tenere i risultati in un progetto |
| Skill `roomve-projects` | Lavorare sui progetti di Roomve Workspace: cartella condivisa del progetto, copie tra progetto e spazio dell'account, attività con la loro issue GitHub sincronizzata (una sola via per aprirle, `Closes #N` nelle PR, issue vecchie agganciate con l'OK della persona), il codice dei repo solo con l'accesso dell'AI |

Serve un account di Roomve nel gruppo di Roomve MCP: il servizio è privato e gli account li dà chi lo gestisce. Nel
plugin non c'è nessun segreto: l'accesso avviene con il login di Roomve, al primo uso. Dalla 2.0.0 (2026-12-03) il
connettore è dentro Workspace e Blender non c'è più; chi aveva la 1.x deve autorizzare di nuovo il connettore.

## Installazione

### Claude Code

```
/plugin marketplace add riftbane/roomve-plugins
/plugin install roomve-mcp@roomve-plugins
```

Poi `/mcp` → `roomve` → *Authenticate*: si apre il login di Roomve e la pagina "Allow access".

**Aggiornamenti automatici**: `/plugin` → *Marketplaces* → `roomve-plugins` → *Enable auto-update* (per i
marketplace aggiunti a mano è spento di default). A mano: `/plugin marketplace update roomve-plugins`.

### Claude (web, desktop, Cowork)

*Personalizza* → *Plugin* → *Aggiungi* → *Aggiungi marketplace*, e scrivere `riftbane/roomve-plugins`. Installare
`roomve-mcp`, poi nella scheda *Connettori* del plugin collegare `roomve` ed entrare con il login di Roomve.

**Aggiornamenti automatici**: attivare *Sincronizza automaticamente* sul marketplace; a mano c'è *Controlla
aggiornamenti*.

### Solo il connettore, senza plugin

Su claude.ai: *Impostazioni* → *Connettori* → *Aggiungi connettore personalizzato*, URL
`https://workspace.roomve.it/mcp` (la scheda «Roomve MCP» della pagina Connect di Workspace lo mostra, con i token
personali). Funziona, ma senza le skill.

## Come arrivano gli aggiornamenti

Claude tiene la copia installata di un plugin finché non cambia il numero `version` in
`roomve-mcp/.claude-plugin/plugin.json`. Quindi **ogni modifica al plugin va pubblicata alzando la versione**:
il controllo automatico del repository (`scripts/check.py`, workflow `check`) fallisce se i file del plugin
cambiano e la versione resta uguale.

| Cambia | Versione |
|---|---|
| Correzioni e ritocchi alle skill | `1.0.0` → `1.0.1` |
| Una skill nuova, una sezione nuova | `1.0.0` → `1.1.0` |
| Cambia l'indirizzo o il nome del connettore, si toglie una skill | `1.0.0` → `2.0.0` |

## Struttura

```
.claude-plugin/marketplace.json        il marketplace: nome e elenco dei plugin
roomve-mcp/
  .claude-plugin/plugin.json           nome, versione, descrizione
  .mcp.json                            il connettore (solo l'indirizzo)
  skills/roomve-mcp/SKILL.md
  skills/roomve-images/SKILL.md
  skills/roomve-projects/SKILL.md
scripts/check.py                       controlli su manifest, skill e versione
```

## Prima di pubblicare una modifica

```sh
python3 scripts/check.py --base origin/main      # manifest, skill, versione alzata
claude plugin validate . && claude plugin validate roomve-mcp
```

Le skill dicono solo cose provate: un comportamento nuovo va prima verificato sul servizio.
