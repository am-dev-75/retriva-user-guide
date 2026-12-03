---
page_id: email-connector
language: it
title: "Il connettore email: uso e configurazione"
applies_to: []
since: "1.10.0"
---
Dove è installato, il connettore email riceve messaggi di posta e li inserisce in una knowledge base. Ha un proprio server SMTP in ricezione: non serve un altro server per ricevere.

**Uso.** Quando scrivi a un cliente, aggiungi in copia nascosta (CCN) l'indirizzo di ingestione. Il messaggio viene letto e indicizzato.

- I messaggi vengono **scartati dopo l'elaborazione**: il connettore non conserva una casella di posta.
- Dopo il prefisso configurato, l'indirizzo del destinatario può contenere, separati da segni più, la KB di destinazione e alcune etichette (tag) da associare ai contenuti. Senza questi elementi il messaggio va nella KB predefinita, senza tag.

**Configurazione (per l'amministratore).** Si configura con un file YAML montato nel contenitore e con variabili d'ambiente con prefisso `EMAIL_AGENT_CONNECTOR_`, che prevalgono sul file. Le impostazioni principali:

- `smtp_port`: porta di ascolto SMTP (predefinita 8025; usa 25 per il normale SMTP);
- `address_prefix`: prefisso della parte locale dell'indirizzo che attiva l'ingestione (predefinito `retriva`);
- `address_domain`: filtro sul dominio (vuoto = qualsiasi dominio);
- `target_kb_id`: KB predefinita (predefinita `default`).

Per consegnare i messaggi al connettore, imposta la consegna SMTP del tuo client verso l'host e la porta del connettore, oppure configura il tuo server di posta perché inoltri a quella porta i messaggi destinati all'indirizzo di ingestione. Il comando `validate` verifica la configurazione e il collegamento al gateway.

Chiedi all'amministratore l'indirizzo da usare nella tua installazione.

## Fonti
- retriva-email-agent-connector/README.md (Purpose, "Plus-addressed metadata", "Configuration", "CLI", "How to send emails to the connector")
