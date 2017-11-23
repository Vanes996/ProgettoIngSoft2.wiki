## Vision
[Mockup in pdf](https://github.com/Vanes996/ProgettoIngSoft2/blob/master/ProgettoIng2.pdf)

L'idea alla base del progetto è quella di creare un portale che risponda alle domande frequenti degli studenti, dando loro le informazioni che non sono riusciti a trovare sul sito dell'università alleviando così il carico di lavoro della segreteria studenti, e diminuendo in tempi di attesa per le risposte.
## Components/Architecture
Per la costruzione del portale verranno usati HTML,CSS,Javascript con Node js e le API di [Dialogflow](https://dialogflow.com/) 
## Organization
La repository inzialmente è formata dal branch master dove verranno pushate solo le feature funzionanti testate e debuggate.
La branching strategy è il feature branching e la struttura dovrebbe essere la seguente:

Master|-----------------------------------------------> 

Feature A |------------------------------------>|

Testing Feature A|------------------------>|

Debug Bug #x of feature A|-------->|

**User stories**
1. Prima Release:
   * utente inserisce topic digitando, oppure inserisce topic a voce, oppure può scegliere il topic tra quelli proposti, vede il topic novità anche cliccabile;
   * utente (una volta scelto il topic da home page) sceglie la domanda desiderata, se non la trova manda mail a segreteria cliccando su "Non è quello che stavi cercando";
   * utente legge la risposta di tipo testo se la risposta non è quella cercata si clicca su "non è quello che stavi cercando?";
   * una volta selezionato la domanda l'utente visualizzerà la risposta e il video e se non era quello che stava cercando clicca su "Non è quello che stavi cercando?";
   * utente scrive la domanda non presente o più specifica direttamente alla segreteria a lui specifica. Clicca invia e il testo della domanda viene copiato nello spazio della sua mail istituzionale con il destinatario corretto in base al suo dipartimento di appartenenza;
2. Seconda Release : 
   * utente chiede direttamente la domanda nella homepage senza passare dalla fase di definizione del topic;
   * gestione delle mail dirette alla segreteria perché non si trovano le risposte dentro il nostro servizio.
Ogni settimana il responsabile segreteria studenti di Povo riceve una mail con un elenco di domande in plain text suddivise per topic (identificato per analisi testo delle singole mail) con la numerosità dei topic e una serie di analytics relative alle visualizzazione delle risposte affinché possa programmare opportune campagne informative verso gli studenti nei periodi indicati delle analytics

Mezzi di comunicazione : Telegram

**Team members**

* Giacomo
* Lorenzo
* Asia
* Matteo
* Marco
* Vanes
* Luca

[waffle.io]( https://waffle.io/Vanes996/ProgettoIngSoft2)
