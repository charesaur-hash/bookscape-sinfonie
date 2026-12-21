# BookSpace · sinfonie

Le colonne sonore dei libri di BookSpace. L'app le scarica da qui la prima volta che apri un libro
e poi le tiene sul telefono, così suonano anche senza internet.

`novita.json` dice all'app le versioni delle sinfonie e i libri nuovi (che non sono dentro l'APK): l'app lo controlla
all'apertura e ogni mezz'ora e, se c'è qualcosa di nuovo, mostra un avviso e scarica.

Ogni cartella è un libro: `indice.json` elenca i file (percorso, byte, impronta, capitoli che lo usano:
`[]` = comune a tutto il libro). L'app scarica prima i file comuni e il capitolo da cui comincia, poi il resto. Le partiture
`partitura-capN.json` dicono cosa suona e dove, `anelli/` e `musica/` sono la musica, `rumori/` gli ambienti,
`suoni/` i sottofondi e (in `eventi-pacco.bin`) i rumori brevi. In `crediti/`, dove c'è, le fonti di ogni suono;
per gli altri libri i crediti sono elencati dentro l'app.

Musica: VSCO 2 Community Edition (Versilian Studios, CC0), riverbero Freesound 423712 (CC0).
Rumori: Freesound, licenze CC0, CC BY 4.0 e CC BY 3.0 come indicato nei file `crediti/` e nei crediti dell'app.

Libri chiesti dai lettori (cartelle `ric-*`, es. `ric-circe`): solo materiale nostro, cioè partiture, musica, rumori,
`allineamento.json` (codici di gruppi di parole con la posizione, per riallineare la sinfonia sul testo del lettore: niente testo)
e tre copertine originali con il loro tema (`copertine.json`). L'esecuzione di queste sinfonie è generata con intelligenza
artificiale (Stable Audio, Stability AI) dalle nostre partiture; composizione, armonie e melodie sono nostre.
Rumori di Circe: Freesound, CC0. I crediti di ogni sinfonia sono anche in `<libro>/crediti-app.json`.
