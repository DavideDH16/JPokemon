# JPokeBattle

**JPokeBattle** è un'applicazione desktop sviluppata in **Java** che simula battaglie Pokémon a turni tra allenatori. Il progetto è stato realizzato con un approccio orientato agli oggetti (OOP), curando sia la logica di gioco che la documentazione architetturale.

## ✨ Funzionalità principali

* **Gestione Utenti e Squadre:** Creazione, selezione e salvataggio dei profili utente e delle rispettive squadre Pokémon.
* **Sistema di Battaglia a Turni:** Gestione delle mosse, dei tipi Pokémon (`Tipo`), dei danni e delle condizioni di vittoria (`Vittoria`).
* **Interfaccia Grafica (GUI):** Schermate dedicate per Home, selezione utenti, arena di battaglia (`SchermataBattaglia`) e schermata di fine partita.
* **Asset Animati:** Integrazione di sprite animati (front, retro e mini-icone) per decine di Pokémon.
* **Persistenza dei Dati:** Salvataggio e caricamento locale di Pokémon, mosse, utenti e squadre tramite file di testo.

## 📁 Struttura del progetto

```text
JPokeBattle/
├── com/jpokemon/             # Codice sorgente Java (logica e GUI)
├── img/                      # Asset grafici, sfondi e sprite animati (front/retro/mini)
├── testo/                    # File di dati (pokemon, mosse, utenti, squadre)
├── doc/                      # Documentazione Javadoc
├── UML_JPokeBattle.drawio.png# Diagramma UML delle classi
└── Relazione JPokeBattle.pdf # Relazione tecnica del progetto
