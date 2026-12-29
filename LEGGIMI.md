# Gestionale Taxi — versione di prova

Copia di prova del Gestionale, completamente staccata da quella vera:

- legge e scrive solo le tabelle `prova_registro`, `prova_posteggi_comuni`, `prova_posteggi_admin`:
  i dati veri (tuoi, di Anthony e di Domenico) da qui non si vedono e non si toccano;
- usa nel telefono una memoria con chiavi sue (`prova:`) e un accesso suo: entrare qui non fa uscire dall'app vera;
- ha la sua cassetta della cache (`taxiprova-`) e non tocca quella dell'app vera;
- in alto mostra la scritta rossa PROVA; l'assistente vocale qui non c'è.

Questi file non si modificano a mano: si costruiscono dal progetto Gestionale-Taxi con
`python3 build.py --prova <cartella di questo repository>`.
