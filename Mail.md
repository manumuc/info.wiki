## SMTP Relay

https://de.wikipedia.org/wiki/SMTP-Relay-Server

SMTP Relay

Als **SMTP-Relay-Server**, **Mail-Relay-Server** oder **Smarthost** wird ein Mail-Server (B) bezeichnet, der von einem Sender (A) E-Mail annimmt und an beliebige Dritte (C) weiterleitet.

A (Sender) → B (Relay-Server) → C (Empfänger)
Ein korrekt konfigurierter SMTP-Relay-Server (Smarthost) leitet E-Mails nur dann weiter, wenn er
- entweder für Mails von A zuständig ist
   Beispiel: ein Kunde (A) darf über den Mailserver seines Providers Mails an beliebige Empfänger (C) versenden.
- und/oder für Mails an C zuständig ist
   Beispiel: Der Mailserver einer Firma (C) nimmt Mails von beliebigen Absendern (A) entgegen.

## Open Relay 
Ein unsicher konfigurierter SMTP-Relay-Server ist ein sogenanntes **Offenes Mail-Relay** und leitet auch E-Mails weiter, bei denen er weder für A noch für C zuständig ist. 
Solche Mailserver werden von Spamversendern zum massenhaften Spam-Versand missbraucht und werden daraufhin häufig auf Blacklists wie DNSBLs gesetzt. 
Nicht nur tatsächliche Mailserver, sondern auch Mitglieder von Botnetzen können offene Relays darstellen.

