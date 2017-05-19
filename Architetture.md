# Architettura alta
Il programma è stato sviluppato in C# e con i seguenti programmi:
* [Unity 5.4.1f](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/Unity-5.4.1f) : utilizzato come motore grafico, per la gestione delle varie scene, per la creazione delle animazioni dei personaggi e dei nemici, creazione script C#;
* [Tiled Map Editor](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/Tiled-Map-Editor) : utilizzato per la creazione delle mappe di gioco e per le collisioni con gli oggetti, successivamente aggiustate su Unity;
* [Tile2Unity]() : utilizzato per l'importazione delle mappe da Tiled a Unity;
* [GameCharacterHub v2.5.4](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/Game-Character-Hub) : utilizzato per la creazione dei personaggi(PG e NPC);
* [FLStudio10](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/FLStudio10) : utilizzato per la creazione delle musiche per il gioco.

I file usati nello sviluppo del gioco sono: script C# (10 per il momento) per la gestione della maggior parte delle cose, sprite di personaggi che ci narreranno la storia e le mappe che andranno a comporre le scene su Unity.
I personaggi presenti nel gioco saranno 11(compreso il personaggio del giocatore), dei quali si suddivideranno in 7 maschi e 3 femmine,i personaggi maschi verranno suddivisi in ruoli: guardie, popolani, capitano delle guardie, vice capitano della guardia cittadina, il re, il nostro avventuriero e l'oste della taverna;
Mentre i personaggi femmina si suddivideranno in : popolane, chieriche e maghe.

# Architettura dettagliata
Le animazioni del personaggio saranno create mediante il tool di animazione di Unity e le singole immagini
dei personaggi che si muovono. Per far si che la telecamera del gioco segua il personaggio creeremo uno 
script apposito come anche quello per la vita e per caricare una nuova scena, per passare da una mappa ad un 
altra. Il personaggio sconfiggerà i nemici utilizzando la spada che avrà un animazione solo nei luoghi dove ci 
saranno nemici e non in luoghi pacifici come città o dentro case, quando la vita del giocatore finisce il livello 
verrà ricaricato, mentre i nemici se vengono sconfitti verranno distrutti come oggetto. Le collisioni nelle mappe verranno realizzate mediante l'uso di Tiled Map Editor e perfezionate su Unity con una semplice funzionalità.
Alcuni oggetti come la telecamera, il personaggio e i nemici verranno salvati nella cartella prefab per non ricrearli 
ogni volta che il personaggio cambia area.