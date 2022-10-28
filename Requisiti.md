## Business
1. Requisiti di Business
   * Simulazione di scenari di guerra diversi con risvolti territoriali e relazionali tra diversi stati
      * Visualizzazione di informazioni e statistiche sia in tempo reale sia un report a fine simulazione
      * Definizione di una configurazione inziale per tutti i parametri della simulazione
      * Interazione con la simulazione per fermare, riprendere o velocizzare il tempo virtuale
      * Presenza di un tempo virtuale basato sul passare dei giorni

## Utente
2. Requisiti Utente
   * Configurazione delle caratteristiche iniziali della simulazione
      * Impostazioni dei singoli Stati
         * Nome 
         * Popolazione
         * Risorse espresse in valore di ricchezza
         * Coordinate dei vertici dello Stato
         * Numero di singole unità che compongono l'esercito
      * Definizione delle relazioni tra tutti gli Stati
      * Caratteristiche delle singole unità
         * Nome
         * Probabilità di successo
         * Gittata 
         * Velocità di spostamento
         * Propria posizione 
         * Numero di utilizzi giornaliero
         * Consumo di risorse per giorno di guerra.
         * l'area di danno (solo unità ad area) 
   * Interazione con la simulazione tramite GUI
      * Pulsanti di pausa, ripresa e velocità della simulazione
   * Visualizzazione dell'andamento della simulazione
      * Visualizzazione dei parametri generali
      * Visualizzazione dei parametri specifici di uno stato cliccando su di esso
      * Visualizzazione delle relazioni, in particolare di guerre e alleanza

## Funzionali
3. Requisiti Funzionali
   * L’ambiente della simulazione è rappresentato logicamente in due dimensioni attraverso una griglia
      * Inizialmente vengono generati un numero prefissato di stati

   * Ciascuna stato occupa un insieme di celle della griglia che corrispondono alla sua area
      * Ogni stato inizia la simulazione in base alle sue alleanze
      * Gli stati alleati verificano di non avere alleati in guerra
         * in caso positivo decide di intervenire in base a determinate strategie
      * Gli stati in guerra mobilitano le proprie truppe verso l'esercito nemico per combattere
   
   * Una unità è un’entità che occupa una posizione all’interno della griglia
      * Durante la guerra le unità si spostano sulle celle
         * Quelle di precisione si muovono verso le unità nemiche
         * Quelle ad area si muovono verso il centro dello stato
      * Dopo ogni giorno vengono calcolati i danni e le perdite, in termini di civili, unità e risorse

## Non Funzionali
4. Requisiti Non Funzionali
   * Estendibilità del sistema

## Implementazione
5. Requisiti di Implementazione
   * Il framework deve essere implementato utilizzando come linguaggio principale Scala.