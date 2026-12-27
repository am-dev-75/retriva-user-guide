---
page_id: acp-activation
language: it
title: "Come si crea un ACP e come si mette in uso"
applies_to: [AGENT_TOOLS_ENABLED, AGENT_ACP_TOOLS_ENABLED]
since: "1.10.0"
---
Un ACP nasce da due tue decisioni: da quali clienti ricavarlo e se il profilo va bene. Chiedere un ACP prepara soltanto una proposta: nulla viene creato o messo in uso finché non lo confermi nella pagina di revisione.

L'ACP ha due passi, come l'ICP e il CCO: prima c'è una **bozza**, poi la **metti in uso**. Finché non la metti in uso, l'ACP in uso non cambia. Vedi anche [ACP, ICP e CCO](acp-and-icp.md).

## Da clienti che nomini tu
1. **Nomina i clienti**, per esempio "crea l'ACP da questi cinque clienti: …". Retriva prepara una sola proposta.
2. **Controlla la proposta.** Mostra ogni azienda con settore, paese, dipendenti e fatturato. Un'azienda senza settore, paese e almeno uno tra dipendenti e fatturato non ha i dati che servono al profilo: la pagina la nomina, dice che cosa manca e ti chiede che cosa fare. Se il paese non è tra i dati accettati, vale quello scritto nella scheda dell'azienda. Puoi nominarne fino a 500.
   - **Procedi senza** è la scelta già impostata: l'azienda resta fuori, con il motivo registrato.
   - **Includile comunque**: l'azienda partecipa con i dati che ha. Quelli mancanti non vengono contati né inventati, e la bozza dell'ACP indica quali aziende sono state incluse così.

   In alternativa puoi arricchirla, cercarne settore e descrizione o inserire i valori nella sua scheda, poi rifare la richiesta. Non puoi includere un'azienda che non è un cliente attivo, o che è archiviata o unita a un'altra.
3. **Conferma.** Retriva crea la coorte con quelle aziende e nessun'altra, la approva e genera la bozza dell'ACP. L'ACP in uso non cambia, a meno che tu non scelga *Metti in uso il nuovo ACP appena è pronto* (vedi sotto). Se i dati di un'azienda sono cambiati dopo la proposta, non viene applicato nulla: rifai la richiesta.
   La generazione richiede di solito meno di un minuto e la pagina dice che è in corso. Alla fine, in cima alla pagina e nel pannello delle modifiche, leggi se l'ACP è stato generato, con nome, versione, ora e link alla sua revisione, oppure perché non lo è stato. Se intanto sei passato a un'altra pagina di Retriva, l'esito compare lì in un avviso che resta finché non lo chiudi. Anche la risposta successiva in chat te lo dice.
   Trovi ogni generazione anche in *Stato del sistema*, scheda *Generazioni ACP*: quelle che aspettano la tua conferma, quelle in corso e quelle finite, con inizio, fine e durata. Se una è fallita, lì leggi perché e che cosa fare.
4. **Decidi sulla bozza** nella sua pagina di revisione, che mostra il profilo, le aziende da cui deriva, l'ACP che sostituisce e che cosa cambia nel testo:
   - **Metti in uso**: la qualifica dei candidati lo usa da subito;
   - **Scarta la bozza**: l'ACP in uso non cambia.

   Puoi anche decidere più tardi: tutte le bozze sono elencate nella scheda ACP di CRM Assistant.

L'ACP è un riassunto dettagliato delle aziende da cui deriva, in italiano e in inglese, scritto da un modello con i loro dati accettati, comprese le descrizioni. Descrive i tuoi clienti e basta: non tiene conto della tua offerta (CCO) e non contiene punteggi né pesi. Non dovrebbe nominare le aziende: se nel testo resta un nome, la pagina della bozza lo segnala e puoi correggerlo. In fondo trovi i dati del gruppo; con almeno dieci aziende, dei settori sono elencati quelli di due o più aziende e degli altri c'è solo il numero. Se il modello non risponde, la bozza non viene creata, la coorte approvata resta e puoi ripetere la richiesta.

Nella pagina della bozza leggi prima il riassunto. Con *Correggi il testo* puoi modificarlo prima di metterlo in uso: correggi entrambe le lingue, perché se differiscono vale quella in italiano. Con meno di dieci aziende il profilo si basa su pochi esempi, e la pagina lo segnala.

## Da una coorte che esiste già
Chiedi, per esempio, "genera l'ACP dalla coorte Clienti 2026". Puoi usare il nome o l'identificativo. Se il nome corrisponde a più coorti, Retriva chiede quale. La proposta è una sola e usa l'ultima versione della coorte:
- se è una **bozza**, la conferma la approva e genera la bozza dell'ACP. Se ci sono aziende ancora da decidere, la conferma decide anche quelle: entrano i clienti attivi con i dati che servono, le altre restano fuori, oppure entrano comunque se lo scegli. La tabella indica quali sono. Le decisioni già prese non cambiano. L'approvazione è definitiva;
- se è **approvata**, genera la bozza dell'ACP e la coorte non cambia;
- se è approvata ma alcune aziende sono prive di dati, scegli nella pagina come sopra. Se procedi senza, Retriva approva una nuova versione della coorte, con le stesse aziende e i dati di oggi. La versione precedente resta nello storico.

"Approva la coorte", senza nominare l'ACP, la approva soltanto. Anche quella pagina offre la scelta sulle aziende prive di dati e decide quelle ancora da decidere.

## Metterlo in uso appena è pronto
Nella pagina di revisione della richiesta c'è la casella *Metti in uso il nuovo ACP appena è pronto*. È spenta, perché in quel momento nessuno ha ancora letto il testo. Se la accendi, il nuovo ACP sostituisce subito quello in uso. Resta comunque una bozza, e Retriva ti dice perché, se il controllo del testo dà un avviso, se nel frattempo è stato messo in uso un altro ACP o se non hai il permesso di metterlo in uso.

## Chi parteciperebbe adesso
Prima di generare l'ACP puoi chiedere, per esempio, "quanti clienti parteciperebbero all'ACP adesso, e che cosa manca agli altri?". Retriva risponde con lo stesso controllo della pagina di revisione: quanti partecipano, quanti no e per quale dato mancante, e per quanti basta accettare valori già trovati. Puoi chiedere i nomi di un gruppo. Non prepara e non cambia nulla.

## Da tutti i clienti
Chiedi, per esempio, "genera l'ACP da tutti i clienti attivi". Retriva li prende tutti da sé, fino a 10.000, con lo stesso controllo descritto sopra, e prepara una sola proposta. La pagina di revisione dice che riguarda tutti i clienti attivi e quanti sono, mostra per prime le aziende prive di dati accettati e ti fa scegliere, come per i clienti nominati: se non cambi nulla restano fuori. Se le aziende sono molte, la tabella ne mostra 200 alla volta, ma la conferma riguarda sempre tutte.

Contano solo i valori accettati: quelli trovati da una ricerca e ancora in attesa di revisione non bastano. Un cliente aggiunto dopo la preparazione della proposta non viene compreso. Se invece cambiano i dati o il ruolo di un cliente già compreso, non viene applicato nulla: rifai la richiesta.

Con migliaia di clienti la generazione può richiedere anche un quarto d'ora.

Se preferisci decidere cliente per cliente, chiedi di preparare la coorte **in bozza**: per ogni membro decidi se includerlo, escluderlo, pesarlo o segnalarlo come anomalo o con dati insufficienti. Poi chiedi di generare l'ACP da quella coorte.

Se chiedi soltanto di creare una coorte, la conferma la crea già approvata: non serve approvarla di nuovo.

C'è un solo ACP in uso alla volta, e ogni messa in uso è registrata. Per tornare a un ACP precedente, aprilo dall'elenco delle versioni precedenti nella scheda ACP e mettilo di nuovo in uso. La stessa scheda dice come si chiama l'ACP in uso e da quanti clienti è stato fatto.

## Il prompt dell'ACP

Nella scheda ACP, sotto il profilo, trovi il prompt: le istruzioni che Retriva dà al modello che scrive l'ACP. Vedi quale versione è in uso, da quando e chi l'ha messa in uso.

Se hai il permesso `EDIT_ACP_PROMPT` puoi modificarlo:
1. Cambia il testo e scegli *Salva la bozza*. Non cambia ancora nulla.
2. Scegli *Metti in uso…*, controlla le differenze e conferma. Lo useranno le prossime generazioni; gli ACP già scritti non cambiano.

Ogni testo messo in uso resta nell'elenco delle versioni. Per tornare a uno precedente, aprilo e mettilo in uso: diventa una nuova versione. La pagina di ogni nuovo ACP dice con quale versione è stato scritto e apre quel testo; di quelli scritti prima di questa funzione c'è solo la sigla.

Se un aggiornamento di Retriva porta un testo nuovo e tu non hai modificato il prompt, il nuovo entra in uso da solo. Se l'hai modificato resta il tuo, e la scheda ti propone di confrontarli.

Il secondo testo, *Istruzioni per leggere le aziende a gruppi*, serve solo con moltissime aziende, circa 1.300 o più.

## Eliminare una coorte

Chiedi in chat, per esempio: «Elimina le coorti Clienti 2025 e Prova». Retriva prepara una sola proposta per tutte, anche se hanno centinaia di membri. La pagina di revisione mostra per ciascuna la data di creazione, le versioni, i membri e gli ACP che ne derivano.

- Una coorte **mai approvata** viene eliminata con le sue versioni e i suoi membri. Non si può recuperare, quindi la pagina chiede una seconda conferma.
- Una coorte **approvata**, o da cui deriva un ACP, viene archiviata: resta nella storia, ma non genera più ACP e non compare negli elenchi. Gli ACP esistenti non cambiano.

Le aziende non vengono mai toccate. Se nel frattempo una delle coorti cambia, non viene applicato nulla e devi ripetere la richiesta.

## Fonti
- retriva-core/specs/102-one-approval/spec.md (una richiesta, una pagina di revisione, una conferma)
- retriva-core/specs/101-acp-prompt/spec.md (prompt dell'ACP: lettura, modifica, versioni)
- retriva-core/specs/099-shorter-acp-text/spec.md (settori elencati e nomi delle aziende)
- retriva-core/specs/098-acp-of-all-active-customers/spec.md (tutti i clienti attivi in una sola proposta)
- retriva-core/specs/096-cco-in-use-and-verdict/spec.md (due passi per ACP, ICP e CCO: bozza e messa in uso)
- retriva-core/specs/086-acp-generation-outcome/spec.md (esito della generazione: pagina, pannello, avviso, chat)
- retriva-core/specs/084-acp-narrative-is-the-profile/spec.md (l'ACP è il riassunto dettagliato, senza CCO né punteggi; testo correggibile nella bozza)
- retriva-core/specs/095-answers-checked-against-data/spec.md (chi parteciperebbe adesso)
- retriva-core/specs/082-acp-from-existing-cohort/spec.md (una proposta da una coorte, scelta sulle aziende prive di dati, nuova versione)
- retriva-crm-assistant/README.md ("How it works": coorte, generazione, approvazione, attivazione)
- retriva-gateway/src/retriva_gateway/agent/tools.py (propose_acp_cohort, update_acp_cohort_member, approve_acp_cohort, generate_acp, activate_acp, rollback_acp_activation)
- retriva-crm-assistant/docs/acp-replacement-activation-slice-c2.md (la sostituzione di un ACP attivo è un'operazione governata separata)
- retriva-core/specs/080-acp-from-chosen-customers/spec.md (una proposta dai clienti nominati, una pagina di revisione per l'ACP)
