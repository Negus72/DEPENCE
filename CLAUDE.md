# CLAUDE.md

Questo file viene letto da Claude all'inizio di ogni sessione, su qualsiasi PC.
Tienilo aggiornato: è la "memoria condivisa" del progetto.

## Obiettivo del progetto
- Script, show e note di lavoro per Depence.
<!-- Completa in 2-3 righe cosa stai costruendo e perché. -->

## Regole per Claude
- Rispondi sempre in italiano.
- Ragiona passo passo e spiega cosa stai facendo.
- Pull, commit e push sono automatici (hook in `.claude/settings.json`). Se all'avvio
  ricevi un avviso di CONFLITTO o di sync non riuscita, segnalalo subito all'utente
  e aiutalo a risolverlo prima di fare altro.
- A fine lavoro: aggiorna la sezione "Stato attuale" qui sotto (comando `/stato`).
- Non usare mai `git push --force`.
- GitHub rifiuta file oltre 100 MB: i file di progetto molto pesanti vanno tenuti
  su OneDrive e qui si annota solo dove si trovano.

## Convenzioni
- Messaggi di commit brevi e in italiano, al presente (es. "Aggiunge sequenza luci").
- Un commit per ogni passo logico concluso.

## Struttura del repository
- `CLAUDE.md` — questo file (obiettivi, regole, stato).
- `GUIDA-SYNC.md` — come lavorare su più PC senza perdere progressi.
- `.claude/settings.json` e `.claude/hooks/` — sincronizzazione automatica con GitHub.
- `.claude/commands/` — comandi `/stato` (aggiorna lo Stato attuale e lo invia) e `/sync` (sincronizza subito).
- `README.md` — presentazione breve.

## Stato attuale
- **Ultimo aggiornamento:** 2026-12-18 (06566-01)
- **Fatto:** creato il repository con sincronizzazione automatica e comandi /stato e /sync.
  Portale PAD 11: ai 3 archi-tubo (Estrusione_su_percorso_..._Luci, _2, _3) assegnati i
  materiali LED_Arco_Piccolo/Medio/Grande e una UV map unica `UV_LED_SX_DX`
  (U 0→1 lungo l'arco da sinistra -X a destra +X, V attorno al tubo) per DMX Matrix
  in Depence R4. Copie: `Portale_PAD11_UV_LED.blend`, backup in `backup/`.
- **In corso:** —
- **Prossimi passi:** completare la sezione "Obiettivo del progetto".
