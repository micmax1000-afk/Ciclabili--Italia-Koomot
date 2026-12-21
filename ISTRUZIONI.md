# Ciclabile Italia - aggiornamento grafica stile Komoot

## Cosa contiene
- `index.html`: nuovo file unico da sostituire a quello nella root del repo.
  Non serve modificare `capacitor.config.json`, `package.json`, icone o workflow.

## Come aggiornare il progetto
1. Fai una copia del vecchio `index.html` (o un branch, per esempio `grafica-komoot`).
2. Sostituisci `index.html` nella root con quello nuovo.
3. Apri il file nel browser o avvia l'app e prova:
   - apertura diretta sulla mappa
   - zoom su una città: devono comparire le ciclabili verdi e gli itinerari blu
   - ricerca di una città italiana
   - pulsante Posizione GPS
   - schede percorso, Salva percorso
   - Registra, poi Ferma e salva, poi esporta GPX da Percorsi
4. Se va bene, commit e push. La build APK esistente non cambia.

## Dati usati
- Mappa: tile CyclOSM su dati OpenStreetMap, attribuzione visibile in mappa.
  Uso leggero secondo la policy OpenStreetMap: se gli utenti crescono,
  passare a un provider tile a pagamento o a tile proprie.
- Ciclabili e itinerari: OpenStreetMap via Overpass API, solo nella zona
  visibile e da zoom 12 in su, per non sovraccaricare il server pubblico.
- Ricerca luoghi: Nominatim, solo su invio del modulo, niente autocomplete
  a ogni lettera (limite pubblico: 1 richiesta al secondo per tutta l'app).
- Percorsi in evidenza: 4 schede curate a mano nel codice, con distanza e
  dislivello indicativi. Il profilo altimetrico è schematico.
- GPS e registrazione: geolocalizzazione del dispositivo, dati salvati in
  locale (localStorage), esportazione GPX.

## Limiti noti / prossimi passi
1. Niente navigazione turn-by-turn: serve un motore di routing.
   Consigliato OpenRouteService (profili cycling-regular, cycling-road,
   cycling-mountain), con chiave API dietro un piccolo proxy, mai in chiaro
   nell'APK.
2. I percorsi in evidenza non hanno ancora la traccia vera sulla mappa:
   aggiungere GPX propri o relazioni OpenStreetMap e calcolare profilo e
   superficie sulla traccia.
3. Registrazione in background: dipende dai permessi Android e dal plugin
   GPS già presente nel progetto, da verificare sul telefono.
4. Foto dei percorsi: usare foto proprie o Wikimedia Commons con licenza
   compatibile, mai foto prese da Komoot o Google.

## Se il vecchio index.html aveva funzioni particolari
Questo file è una riscrittura completa dell'interfaccia, perché dal repo
pubblico non è stato possibile leggere il contenuto del vecchio file.
Se c'erano funzioni da mantenere, vanno reinserite sopra questa base.
