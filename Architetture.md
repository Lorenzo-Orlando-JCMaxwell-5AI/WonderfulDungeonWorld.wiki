# Architettura alta
Il programma è stato sviluppato in C# e con i seguenti programmi:
* [Unity 5.4.1f](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/Unity-5.4.1f): utilizzato come motore grafico, per la gestione delle varie scene, per la creazione delle animazioni dei personaggi e dei nemici, creazione script C#;
* [Tiled Map Editor](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/Tiled-Map-Editor): utilizzato per la creazione delle mappe di gioco e per le collisioni con gli oggetti, successivamente aggiustate su Unity;
* [Tile2Unity](http://www.seanba.com/tiled2unity): utilizzato per l'importazione delle mappe da Tiled a Unity;
* [GameCharacterHub v2.5.4](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/Game-Character-Hub): utilizzato per la creazione dei personaggi(PG e NPC);
* [FLStudio10](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/wiki/FLStudio10): utilizzato per la creazione delle musiche per il gioco.

I file usati nello sviluppo del gioco sono: script C# (10 per il momento) per la gestione della maggior parte delle cose, sprite di personaggi che ci narreranno la storia e le mappe che andranno a comporre le scene su Unity.
I personaggi presenti nel gioco saranno 11 (compreso il personaggio del giocatore), dei quali si suddivideranno in 7 maschi e 3 femmine,i personaggi maschi verranno suddivisi in ruoli: guardie, popolani, capitano delle guardie, vice capitano della guardia cittadina, il re, il nostro avventuriero e l'oste della taverna;
Mentre i personaggi femmina si suddivideranno in : popolane, chieriche e maghe. Le mappe per il momento sono 8 tra le principali la città dove il protagonista inizia, la sua casa e una strada che conduce al regno. I suoni per ora sono 2 che verranno utilizzati nei vari ambienti per esempio la città.

# Architettura dettagliata
Le animazioni del personaggio saranno create mediante il tool di animazione di Unity e le singole immagini
dei personaggi che si muovono. 

Gli script utilizzati per lo sviluppo del gioco sono:
* [CameraController](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/blob/Test/WonderfulDungeonWorld/Assets/Script/CameraController.cs) che controlla la telecamera, che seguirà il personaggio;
* [EnemyHealthManager](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/blob/Test/WonderfulDungeonWorld/Assets/Script/EnemyHealthManager.cs) è uno script per i nemici che tiene conto della vita dei nemici e la scala con gli attacchi del personaggio;
* [LoadNewArea](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/blob/Test/WonderfulDungeonWorld/Assets/Script/LoadNewArea.cs) che permette di caricare una nuova area passando sopra una determinata zona;
* [SlimeController](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/blob/Test/WonderfulDungeonWorld/Assets/Script/SlimeControler.cs) che gestisce il movimento random degli slime;
* [PlayerController](https://github.com/Lorenzo-Orlando-JCMaxwell-5AI/WonderfulDungeonWorld/blob/Test/WonderfulDungeonWorld/Assets/Script/PlayerController.cs) gestisce il movimento del giocatore e la sua animazione di attacco.

Il personaggio sconfiggerà i nemici utilizzando la spada che avrà un animazione solo nei luoghi dove ci 
saranno nemici e non in luoghi pacifici come città o dentro case, quando la vita del giocatore finisce il livello 
verrà ricaricato, mentre i nemici se vengono sconfitti verranno distrutti come oggetto. Le collisioni nelle mappe verranno realizzate mediante l'uso di Tiled Map Editor e perfezionate su Unity con una semplice funzionalità.
Alcuni oggetti come la telecamera, il personaggio e i nemici verranno salvati nella cartella prefab per non ricrearli 
ogni volta che il personaggio cambia area.