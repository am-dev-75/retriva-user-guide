---
page_id: email-connector
language: en
title: "The email connector: use and configuration"
applies_to: []
since: "1.10.0"
---
Where it is installed, the email connector receives email messages and ingests them into a knowledge base. It has its own receiving SMTP server: no other server is needed to receive.

**Use.** When you write to a customer, add the ingestion address in BCC. The message is read and indexed.

- Messages are **discarded after processing**: the connector keeps no mailbox.
- After the configured prefix, the recipient address can carry, separated by plus signs, the target KB and some tags to attach to the content. Without them the message goes to the default KB with no tags.

**Configuration (for the administrator).** It is configured with a YAML file mounted in the container and with environment variables prefixed `EMAIL_AGENT_CONNECTOR_`, which override the file. The main settings:

- `smtp_port`: the SMTP listening port (default 8025; use 25 for standard SMTP);
- `address_prefix`: the prefix of the address's local part that triggers ingestion (default `retriva`);
- `address_domain`: a domain filter (empty = any domain);
- `target_kb_id`: the default KB (default `default`).

To deliver messages to the connector, set your client's SMTP delivery to the connector's host and port, or configure your mail server to forward the messages for the ingestion address to that port. The `validate` command checks the configuration and the connection to the gateway.

Ask your administrator for the address to use in your installation.

## Sources
- retriva-email-agent-connector/README.md (Purpose, "Plus-addressed metadata", "Configuration", "CLI", "How to send emails to the connector")
