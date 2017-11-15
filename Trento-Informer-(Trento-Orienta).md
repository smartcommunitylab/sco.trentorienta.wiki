Trento Informer (Trento Orienta) delivers information (events, notifications) related to city of Trento and allows user to personalize their's choice of interested events/sources. The information is obtained from Trento city council using exposed APIs for fetching information in following categories.

* Notifications from Comune of Trento.
* Notifications about found objects(cell phones, wallets, documents etc).
* Upcoming happenings, events in the city.
* Videos of Trento Informer.

Trento Informer provides a unique and always updated access point to information concerning the City of Trento (e.g.: alerts, events, lost and found, videos and much more).

|      |  |
| ---      | ---       |
| ![](https://lh3.googleusercontent.com/cYSCr6Vh7KouSzGZAgyTtlX7CfLzIgYxuAr9iGKWUCMsXGKF2Lil2VffRXo-c4loqw=h900-rw) | ![](https://lh3.googleusercontent.com/hY6IZ8wfbRlw6OVoPjjghXfO--w5IcdN1sflRMCPAwT3Op1YQ5Y9SmXeDqwn0VJ-6w=h900-rw)         |

The Trento Informer app on playstore allows users to navigate alerts by themes (e.g. youth, mobility, police, waste) information sources that feed the application (e.g. alerts and events published on the Municipality's website) or tags (e.g. education, parks and green areas) that are associated to the notifications.

Alerts can be visualized in different flavours: in a list, on a map, within a calendar. Users can search and filter alerts, as well as store preferred sources, themes, and individual alerts into the "favorites" section of the app.

Real time push notifications will also be soon implemented to allow users to stay informed about novelties concerning topics of interest.

API guide
===========

Trento Informer (Trento Orienta) building block exposes a set of APIs for fetching events information:

+ Read event  (/api/event)
+ Search events (api/events)
+ Get event sources (/api/sources)
+ Get event themes (/api/themes)
+ Get event tags (/api/tags)

REST API
--------

Read event
----------

Allows user to fetch an event information providing the event id. The output response can be fetch in JSON/XML format specifying the corresponding 'content-type' header.

**Parameters**
```
+ id (request param) : determines the id of event. [mandatory | STRING]. 
```

**Request**
```
  GET /api/event HTTPS/1.1
  Host: tn.smartcommunitylab.it
  ContextPath: trentorienta
```

**Response**
```
Content-type: application/json | application/xml
```

**Sample Usage**

```
  https://tn.smartcommunitylab.it/trentorienta/api/event?id=avvisi_1126997
```

**Sample response**
```
{
  "id": "avvisi_1126997",
  "source": "Avvisi del Comune di Trento",
  "title": "Trento, città del Natale 2017",
  "description": "Si avvicina Natale e anche la nostra città si prepara organizzando un ricco cartellone di iniziative pensate per coinvolgere cittadini e turisti in questo magico periodo che ha la capacità di toccare i sentimenti più profondi e farci tornare bambini.\nDal 18 novembre fino al 6 gennaio il Comune propone una nuova edizione di Trento, città del Natale, che coinvolge vari luoghi, con nuovi allestimenti e iniziative che mettono in luce una città ricca non solo di storia e cultura ma anche di tradizioni e di sapori.\nAccanto all’immancabile Mercatino di Natale di piazza Fiera e piazza Cesare Battisti, numerosi gli appuntamenti che accompagneranno i turisti lungo le vie più nascoste del centro storico della città alla riscoperta delle emozioni legate alla magia del Natale tipiche del nostro territorio.\nPiazza Santa Maria Maggiore sarà la piazza dedicata ai bambini e alle loro famiglie, dove sarà possibile fare un viaggio fantastico all'interno della Magica Fabbrica del Natale, un luogo caldo e coperto, con un'ambientazione ricca di fascino e diversi laboratori creativi a tema, dove non mancherà Babbo Natale, con cui si potrà scattare una fotografia, e ci sarà la possibilità di acquistare un oggetto personalizzato con la propria foto.\nLa fabbrica, allestita da Flover e animata da Il Trentino dei bambini, sarà aperta da sabato 18 novembre fino al 24 dicembre, tutti i venerdì pomeriggio, il sabato e la domenica. Il costo d'ingresso, 5 euro per tutti sopra i due anni compiuti, comprende laboratori e sorprese magiche per i bambini.\nLa piazza si animerà inoltre lungo tutto il periodo natalizio grazie agli appuntamenti musicali, culturali ed enogastronomici proposti da alcune associazioni della città coordinate dal Comitato per la rinascita di Torre Vanga.\nUn lavoro di sinergia attivato anche in altri luoghi, come via Suffragio, via Roggia Grande e via Santa Croce, dove alcuni operatori economici in collaborazione con alcune associazioni culturali scenderanno in piazza per promuovere ed organizzare eventi natalizi, animando anche i luoghi più nascosti della città.A pochi passi da piazza Santa Maria Maggiore, piazza Duomo si vestirà a festa con il maestoso albero di Natale illuminato con magici giochi di luce, ai piedi del quale si potrà ammirare uno dei più famosi presepi del Trentino, con la sua capanna e le sue statue a grandezza naturale realizzato dai maestri artigiani di Tesero grazie alla collaborazione dell'Associazione Amici del presepio del paese della Val di Fiemme.L'allestimento dell'albero illuminato in piazza Duomo è stato realizzato grazie alla preziosa collaborazione del servizio attività edilizia, dell'Azienda forestale Trento&nbsp; Sopramonte, dell'Azienda per il turismo Trento, Monte Bondone e Valle dei Laghi,&nbsp; degli operatori economici di piazza Duomo (Atena srl, Calzedonia, Café 34, Caffé Italia, Caffé Portici, Caffé Tridente, Demattè Frutta e verdura, Farmacia Dall'Armi, Grom, Ives-Rochér, Oreficeria Cuel, Oreficeria Nardelli &amp; Garzetti, Pasticceria Le Note, Scrigno del Duomo, Tim) e degli sponsor (Cavit, Forst, Enterprise s.r.l., Braocaffè, Cassa Rurale di Trento, Trentino Marketing).Il punto informazioni dell'Azienda per il turismo Trento, Monte Bondone, Valle dei Laghi, presente in piazza, diventerà il punto di riferimento di turisti e residenti che vorranno programmare la propria giornata gustando appieno la città con tutto ciò che questa offre durante l'intero periodo natalizio.\nE per i più piccini, proprio da piazza Duomo ci sarà la possibilità di salire sul trenino di Natale che tutti i giorni accompagnerà i bambini e le loro famiglie alla scoperta delle più belle vie del centro storico illuminate a festa.\nAll'ingresso di palazzo Thun, in via Belenzani, troveranno spazio i piccoli alberi del concorso Natale CreatTivo: alberi, riciclo e solidarietà, realizzati con materiale di riciclo e ideati dai 250 bambini di dieci classi della città. I loro alberelli saranno accompagnati da una lettera di auguri alla città e ai suoi abitanti.\nChi deciderà di raggiungere Trento immergendosi subito nella magia nel Natale potrà utilizzare i comodi e caratteristici treni storici. Al loro arrivo saranno accolti dal presepe in legno realizzato dagli studenti del Centro di formazione professionale Enaip di Villazzano e dell'Istituto d'arte Alessandro Vittoria, allestito nel parco di piazza Dante, illuminata da un grande albero di Natale lungo il listone, per poi lasciarsi coinvolgere dalle allegre note delle bande cittadine che li accompagneranno verso il cuore della città.\nIn questo clima di festa non si possono dimenticare le tante associazioni di volontariato che in Trentino operano per finanziare numerosi progetti di solidarietà. Queste troveranno spazio in via Garibaldi nelle tre casette del tradizionale Mercatino di Natale del volontariato e della solidarietà per offrire i propri prodotti artigianali a quanti desiderano fare un regalo non dimenticando i più bisognosi.\nL’invito quindi è quello di scoprire la città, giorno dopo giorno, lasciandosi trasportare dal suono melodioso e caratteristico dei gruppi itineranti che con zampogne e stelle comete faranno rivivere le vecchie armonie e così sperimentare emozioni senza tempo. \nSabato 23 dicembre alle 16 il sindaco porgerà gli auguri alla cittadinanza in piazza Duomo. Alle 16.30 un corteo composto dai figuranti di Villamontagna, dal Coro Pastori del Calisio e dal duo Aires giungerà in piazza proponendo un racconto della Natività alternato a canti natalizi e un suggestivo presepio vivente.\nLo spettacolo, a cura de Gli Amici Luci di Pila in collaborazione con il Comitato S. Rocco di Tavernaro, verrà replicato alle 18.La città festeggerà il Capodanno in piazza Duomo, mentre il brindisi dei più piccoli è in programma in piazza Santa Maria Maggiore nel pomeriggio del 1° gennaio con laboratori e animazione.Per ulteriori informazioniaccedi a tutti i singoli eventi, da novembre 2017 a gennaio 2018: &quot;Trento, città del Natale&quot; e il Mercatino di NatalePer contatti\nUfficio cultura e turismo\nvia Orfane, 15 numero verde 800 017615www.trentocultura.it\nAzienda per il turismo Trento, Monte Bondone, Valle dei Laghi\npiazza Dante, 24 n. tel. 0461.216000info@discovertrento.it - www.discovertrento.it",
  "shortAbstract": "Dal 18 novembre fino al 6 gennaio il Comune propone una nuova edizione di Trento, città del Natale, che coinvolge vari luoghi, con nuovi allestimenti e iniziative che mettono in luce una città ricca non solo di storia e cultura ma anche di tradizioni e di sapori.",
  "category": "Avvisi",
  "image": "http://www.comune.trento.it/var/comunetn/storage/images/comunicazione/il-comune-informa/ufficio-stampa/comunicati-stampa/trento-citta-del-natale-2017/10870151-1-ita-IT/Trento-citta-del-Natale-2017.jpg",
  "eventStart": null,
  "eventTiming": null,
  "themes": "Avvisi",
  "tags": [
    "Avvisi"
  ],
  "eventDate": null,
  "coordX": 46,
  "coordY": 11,
  "created": "201711150000",
  "eventoDate": null,
  "createdDate": null,
  "toTime": 0,
  "address": "Comune di Trento",
  "web": "http://www.comune.trento.it/Comunicazione/Il-Comune-informa/Ufficio-stampa/Comunicati-stampa/Trento-citta-del-Natale-2017"
}
```

Search events
-------------

Allows user to search events providing the search parameters. The output response can be fetch in JSON/XML format specifying the corresponding 'content-type' header.

**Parameters**
```
+ start (request param) : Page number. 
+ size (request param): Specify the number of events to display in page.
+ source[] (request param): String array source for e.g. (Avvisi del Comune di Trento,Eventi del Comune di Trento).
+ tag[] (request param): String array tags for e.g. (Economia e diritto,Sport).
+ themes[] (request param): String array themes for e.g. (Formazione, Economia e diritto).
+ fromDateStr (request param): Date string YYYYMMddhhmm (201710130916).
+ sortForList (request param): Sorting Order 1-DESC/0-ASC.
+ filter (request param): Filter text.
		
```

**Request**
```
  GET /api/events HTTPS/1.1
  Host: tn.smartcommunitylab.it
  ContextPath: trentorienta
```

**Response**
```
Content-type: application/json | application/xml
```

**Sample Usage**

With search options
```
  http://localhost:8080/trentorienta/api/events?start=0&size=10&source=Avvisi del Comune di Trento,Eventi del Comune di Trento&themes=Economia e diritto,sport
```
Without search options
```
  http://localhost:8080/trentorienta/api/events
```

**Sample response**
```
{
    "content": [
        {
            "id": "avvisi_1126997",
            "source": "Avvisi del Comune di Trento",
            "title": "Trento, città del Natale 2017",
            "description": "Si avvicina Natale e anche la nostra città si prepara organizzando un ricco cartellone di iniziative pensate per coinvolgere cittadini e turisti in questo magico periodo che ha la capacità di toccare i sentimenti più profondi e farci tornare bambini.\nDal 18 novembre fino al 6 gennaio il Comune propone una nuova edizione di Trento, città del Natale, che coinvolge vari luoghi, con nuovi allestimenti e iniziative che mettono in luce una città ricca non solo di storia e cultura ma anche di tradizioni e di sapori.\nAccanto all’immancabile Mercatino di Natale di piazza Fiera e piazza Cesare Battisti, numerosi gli appuntamenti che accompagneranno i turisti lungo le vie più nascoste del centro storico della città alla riscoperta delle emozioni legate alla magia del Natale tipiche del nostro territorio.\nPiazza Santa Maria Maggiore sarà la piazza dedicata ai bambini e alle loro famiglie, dove sarà possibile fare un viaggio fantastico all'interno della Magica Fabbrica del Natale, un luogo caldo e coperto, con un'ambientazione ricca di fascino e diversi laboratori creativi a tema, dove non mancherà Babbo Natale, con cui si potrà scattare una fotografia, e ci sarà la possibilità di acquistare un oggetto personalizzato con la propria foto.\nLa fabbrica, allestita da Flover e animata da Il Trentino dei bambini, sarà aperta da sabato 18 novembre fino al 24 dicembre, tutti i venerdì pomeriggio, il sabato e la domenica. Il costo d'ingresso, 5 euro per tutti sopra i due anni compiuti, comprende laboratori e sorprese magiche per i bambini.\nLa piazza si animerà inoltre lungo tutto il periodo natalizio grazie agli appuntamenti musicali, culturali ed enogastronomici proposti da alcune associazioni della città coordinate dal Comitato per la rinascita di Torre Vanga.\nUn lavoro di sinergia attivato anche in altri luoghi, come via Suffragio, via Roggia Grande e via Santa Croce, dove alcuni operatori economici in collaborazione con alcune associazioni culturali scenderanno in piazza per promuovere ed organizzare eventi natalizi, animando anche i luoghi più nascosti della città.A pochi passi da piazza Santa Maria Maggiore, piazza Duomo si vestirà a festa con il maestoso albero di Natale illuminato con magici giochi di luce, ai piedi del quale si potrà ammirare uno dei più famosi presepi del Trentino, con la sua capanna e le sue statue a grandezza naturale realizzato dai maestri artigiani di Tesero grazie alla collaborazione dell'Associazione Amici del presepio del paese della Val di Fiemme.L'allestimento dell'albero illuminato in piazza Duomo è stato realizzato grazie alla preziosa collaborazione del servizio attività edilizia, dell'Azienda forestale Trento&nbsp; Sopramonte, dell'Azienda per il turismo Trento, Monte Bondone e Valle dei Laghi,&nbsp; degli operatori economici di piazza Duomo (Atena srl, Calzedonia, Café 34, Caffé Italia, Caffé Portici, Caffé Tridente, Demattè Frutta e verdura, Farmacia Dall'Armi, Grom, Ives-Rochér, Oreficeria Cuel, Oreficeria Nardelli &amp; Garzetti, Pasticceria Le Note, Scrigno del Duomo, Tim) e degli sponsor (Cavit, Forst, Enterprise s.r.l., Braocaffè, Cassa Rurale di Trento, Trentino Marketing).Il punto informazioni dell'Azienda per il turismo Trento, Monte Bondone, Valle dei Laghi, presente in piazza, diventerà il punto di riferimento di turisti e residenti che vorranno programmare la propria giornata gustando appieno la città con tutto ciò che questa offre durante l'intero periodo natalizio.\nE per i più piccini, proprio da piazza Duomo ci sarà la possibilità di salire sul trenino di Natale che tutti i giorni accompagnerà i bambini e le loro famiglie alla scoperta delle più belle vie del centro storico illuminate a festa.\nAll'ingresso di palazzo Thun, in via Belenzani, troveranno spazio i piccoli alberi del concorso Natale CreatTivo: alberi, riciclo e solidarietà, realizzati con materiale di riciclo e ideati dai 250 bambini di dieci classi della città. I loro alberelli saranno accompagnati da una lettera di auguri alla città e ai suoi abitanti.\nChi deciderà di raggiungere Trento immergendosi subito nella magia nel Natale potrà utilizzare i comodi e caratteristici treni storici. Al loro arrivo saranno accolti dal presepe in legno realizzato dagli studenti del Centro di formazione professionale Enaip di Villazzano e dell'Istituto d'arte Alessandro Vittoria, allestito nel parco di piazza Dante, illuminata da un grande albero di Natale lungo il listone, per poi lasciarsi coinvolgere dalle allegre note delle bande cittadine che li accompagneranno verso il cuore della città.\nIn questo clima di festa non si possono dimenticare le tante associazioni di volontariato che in Trentino operano per finanziare numerosi progetti di solidarietà. Queste troveranno spazio in via Garibaldi nelle tre casette del tradizionale Mercatino di Natale del volontariato e della solidarietà per offrire i propri prodotti artigianali a quanti desiderano fare un regalo non dimenticando i più bisognosi.\nL’invito quindi è quello di scoprire la città, giorno dopo giorno, lasciandosi trasportare dal suono melodioso e caratteristico dei gruppi itineranti che con zampogne e stelle comete faranno rivivere le vecchie armonie e così sperimentare emozioni senza tempo. \nSabato 23 dicembre alle 16 il sindaco porgerà gli auguri alla cittadinanza in piazza Duomo. Alle 16.30 un corteo composto dai figuranti di Villamontagna, dal Coro Pastori del Calisio e dal duo Aires giungerà in piazza proponendo un racconto della Natività alternato a canti natalizi e un suggestivo presepio vivente.\nLo spettacolo, a cura de Gli Amici Luci di Pila in collaborazione con il Comitato S. Rocco di Tavernaro, verrà replicato alle 18.La città festeggerà il Capodanno in piazza Duomo, mentre il brindisi dei più piccoli è in programma in piazza Santa Maria Maggiore nel pomeriggio del 1° gennaio con laboratori e animazione.Per ulteriori informazioniaccedi a tutti i singoli eventi, da novembre 2017 a gennaio 2018: &quot;Trento, città del Natale&quot; e il Mercatino di NatalePer contatti\nUfficio cultura e turismo\nvia Orfane, 15 numero verde 800 017615www.trentocultura.it\nAzienda per il turismo Trento, Monte Bondone, Valle dei Laghi\npiazza Dante, 24 n. tel. 0461.216000info@discovertrento.it - www.discovertrento.it",
            "shortAbstract": "Dal 18 novembre fino al 6 gennaio il Comune propone una nuova edizione di Trento, città del Natale, che coinvolge vari luoghi, con nuovi allestimenti e iniziative che mettono in luce una città ricca non solo di storia e cultura ma anche di tradizioni e di sapori.",
            "category": "Avvisi",
            "image": "http://www.comune.trento.it/var/comunetn/storage/images/comunicazione/il-comune-informa/ufficio-stampa/comunicati-stampa/trento-citta-del-natale-2017/10870151-1-ita-IT/Trento-citta-del-Natale-2017.jpg",
            "eventStart": null,
            "eventTiming": null,
            "themes": "Avvisi",
            "tags": [
                "Avvisi"
            ],
            "eventDate": null,
            "coordX": 46,
            "coordY": 11,
            "created": "201711150000",
            "eventoDate": null,
            "createdDate": null,
            "toTime": 0,
            "address": "Comune di Trento",
            "web": "http://www.comune.trento.it/Comunicazione/Il-Comune-informa/Ufficio-stampa/Comunicati-stampa/Trento-citta-del-Natale-2017"
        },
        {
            "id": "avvisi_1127038",
            "source": "Avvisi del Comune di Trento",
            "title": "Servizio di nido di infanzia presso le strutture G. Rodari, Martignano, Clarina e La Mongolfiera: bando di gara in pubblicazione",
            "description": "Si ricorda che il bando di gara per l'affidamento del &quot;servizio di nido d'infanzia a tempo pieno (4 lotti)&nbsp;presso le strutture G. Rodari, Martignano, Clarina e La Mongolfiera&quot; completo di tutti gli allegati e le note di chiarimento è in pubblicazione sul sito internet di questa Amministrazione dal 6 ottobre 2017 all'11 dicembre 2017.Il termine di scadenza per la presentazione delle offerte è fissato alle ore 12 del giorno 11 dicembre 2017.&nbsp;",
            "shortAbstract": "Si ricorda che il bando di gara per l'affidamento del &quot;servizio di nido d'infanzia a tempo pieno (4 lotti)&nbsp;presso le strutture G. Rodari, Martignano, Clarina e La Mongolfiera&quot; completo di tutti gli allegati e le note di chiarimento è in pubblicazione sul sito internet di questa Amministrazione dal 6 ottobre 2017 all'11 dicembre 2017.Il termine di scadenza per la presentazione delle offerte è fissato alle ore 12 del giorno 11 dicembre 2017.&nbsp;",
            "category": "Nidi d'infanzia",
            "image": "http://www.comune.trento.it/var/comunetn/storage/images/comunicazione/il-comune-informa/avvisi-e-scadenze/avvisi/servizio-di-nido-di-infanzia-presso-le-strutture-g.-rodari-martignano-clarina-e-la-mongolfiera-bando-di-gara-in-pubblicazione/10870623-1-ita-IT/Servizio-di-nido-di-infanzia-presso-le-strutture-G.-Rodari-Martignano-Clarina-e-La-Mongolfiera-bando-di-gara-in-pubblicazione.png",
            "eventStart": null,
            "eventTiming": null,
            "themes": "Nidi d'infanzia",
            "tags": [
                "Nidi d'infanzia"
            ],
            "eventDate": null,
            "coordX": 46,
            "coordY": 11,
            "created": "201711150000",
            "eventoDate": null,
            "createdDate": null,
            "toTime": 0,
            "address": "Comune di Trento",
            "web": "http://www.comune.trento.it/Comunicazione/Il-Comune-informa/Avvisi-e-scadenze/Avvisi/Servizio-di-nido-di-infanzia-presso-le-strutture-G.-Rodari-Martignano-Clarina-e-La-Mongolfiera-bando-di-gara-in-pubblicazione"
        }
    ],
    "last": false,
    "totalPages": 192,
    "totalElements": 384,
    "size": 2,
    "number": 0,
    "sort": null,
    "numberOfElements": 2,
    "first": true
}
```

Get event sources
-----------------

Allows user to fetch event source categories list. The output response can be fetch in JSON/XML format specifying the corresponding 'content-type' header.

**Parameters**
+ start (request param) : Page number. 
+ size (request param): Specify the number of events to display in page.

**Request**
```
  GET /api/sources HTTPS/1.1
  Host: tn.smartcommunitylab.it
  ContextPath: trentorienta
```

**Response**
```
Content-type: application/json | application/xml
```

**Sample Usage**

```
  https://tn.smartcommunitylab.it/trentorienta/api/sources
```

**Sample response**
```
{
    "Avvisi del Comune di Trento": 322,
    "Eventi del Comune di Trento": 62,
    "Avvisi oggetti rinvenuti": 25,
    "Video di TrentoInforma": 101
}
```

Get event themes
----------------

Allows user to fetch event themes categories list. The output response can be fetch in JSON/XML format specifying the corresponding 'content-type' header.

**Parameters**
+ start (request param) : Page number. 
+ size (request param): Specify the number of themes to display in page.

**Request**
```
  GET /api/sources HTTPS/1.1
  Host: tn.smartcommunitylab.it
  ContextPath: trentorienta
```

**Response**
```
Content-type: application/json | application/xml
```

**Sample Usage**

```
  https://tn.smartcommunitylab.it/trentorienta/api/themes
```

**Sample response**
```
{
    "Economia e diritto": 1,
    "Mobilità alternativa": 6,
    "Statistica e censimenti": 4,
    "Formazione": 2,
    "Istruzione": 3,
    "Giovani": 10,
    "Lavori pubblici": 32,
    "Sport": 11,
    "Organi istituzionali (comprese commissioni e comitati)": 1,
    "Occupazione e lavoro": 2,
    "Famiglia e minori": 5,
    "Sicurezza": 6,
    "Turismo": 12,
    "Iniziative varie": 2,
    "Rifiuti ed igiene urbana": 6,
    "Comunicazione istituzionale": 47,
    "Decentramento amministrativo e partecipazione": 9,
    "Mostre": 18,
    "Urbanistica": 1,
    "Fotografia, pittura, scultura, disegno e fumetti": 3,
    "Spettacoli": 8,
    "Mobilità e traffico urbano": 14,
    "Feste, mercati e fiere": 29,
    "Accesso agli atti e trasparenza": 5,
    "Associazioni e volontariato": 5,
    "Biblioteche": 7,
    "Musica, teatro e danza": 3,
    "Bilanci e gestione contabile": 1,
    "Concorsi e gare": 2,
    "Toponomastica e numerazione civica": 1,
    "Sale, spazi e attrezzature comunali": 1,
    "Pubblici esercizi": 1,
    "Anziani": 3,
    "Parchi, giardini, verde e animali": 10,
    "Nidi d'infanzia": 7,
    "Strutture comunali": 5,
    "Riconoscimenti": 2,
    "Prezzi": 1,
    "Avvisi": 145,
    "Informatica, matematica e telecomunicazioni": 2,
    "Casa ed edilizia": 6,
    "Concessioni ed autorizzazioni": 3,
    "Servizio mensa": 1,
    "Diversamente abili": 1,
    "Polizia": 10,
    "Energia": 1,
    "Funzionamento interno": 2,
    "Qualità": 3,
    "Orario e chiusura degli uffici": 1,
    "Piani e programmi": 5,
    "Cinema": 1,
    "Agricoltura": 2,
    "Anagrafe": 1,
    "Tasse, imposte e tariffe": 1,
    "Commercio fisso e ambulante": 2,
    "Contributi": 1,
    "Beni comuni": 1,
    "Letteratura, poesia e intrattenimento": 10,
    "Incontri, convegni e conferenze": 5,
    "Attività culturali e ricreative": 13,
    "Acquisti e vendite di immobili": 2,
    "Acqua, aria, suolo e sottosuolo": 1,
    "Servizi funerari e cimiteriali": 3,
    "Stato civile": 1
}
```

Get event tags
--------------

Allows user to fetch event tags categories list. The output response can be fetch in JSON/XML format specifying the corresponding 'content-type' header.

**Parameters**
+ start (request param) : Page number. 
+ size (request param): Specify the number of events to display in page.

**Request**
```
  GET /api/sources HTTPS/1.1
  Host: tn.smartcommunitylab.it
  ContextPath: trentorienta
```

**Response**
```
Content-type: application/json | application/xml
```

**Sample Usage**

```
  https://tn.smartcommunitylab.it/trentorienta/api/tags
```

**Sample response**
```
{
    "Economia e diritto": 1,
    "Mobilità alternativa": 5,
    "Statistica e censimenti": 4,
    "Intrattenimento - tempo libero": 29,
    "Formazione": 2,
    "Istruzione": 3,
    "Giovani": 10,
    "Classica": 1,
    "Lavori pubblici": 32,
    "Musica-teatro-e-danza": 2,
    "Sport": 11,
    "Argomenti": 33,
    "Politica": 1,
    "Organi istituzionali (comprese commissioni e comitati)": 1,
    "Occupazione e lavoro": 2,
    "Famiglia e minori": 5,
    "Turismo": 12,
    "Sicurezza": 6,
    "Rifiuti ed igiene urbana": 4,
    "Comunicazione istituzionale": 46,
    "Decentramento amministrativo e partecipazione": 9,
    "Arte": 18,
    "Organizzazione-del-comune": 1,
    "Urbanistica": 1,
    "Fotografia, pittura, scultura, disegno e fumetti": 1,
    "Mobilità e traffico urbano": 14,
    "Istruzione-cultura-sport-e-tempo-libero": 6,
    "Diversamente-abili": 1,
    "Accesso agli atti e trasparenza": 5,
    "Parchi-giardini-verde-e-animali": 2,
    "Scienze sociali": 6,
    "Associazioni e volontariato": 4,
    "Biblioteche": 7,
    "Musica, teatro e danza": 1,
    "Bilanci e gestione contabile": 1,
    "Affari-amministrativi-e-legali": 1,
    "Concorsi e gare": 2,
    "Toponomastica e numerazione civica": 1,
    "Sale, spazi e attrezzature comunali": 1,
    "Mobilita-alternativa": 1,
    "Pubblici esercizi": 1,
    "Anziani": 3,
    "Nidi d'infanzia": 7,
    "Parchi, giardini, verde e animali": 8,
    "Piani-e-programmi": 1,
    "Strutture comunali": 5,
    "Comunicazione-istituzionale": 1,
    "Programmazione-e-contabilita": 1,
    "Riconoscimenti": 2,
    "Prezzi": 1,
    "Avvisi": 77,
    "Informatica, matematica e telecomunicazioni": 2,
    "Ambiente-territorio-casa-e-mobilita": 5,
    "Casa ed edilizia": 6,
    "Ambiente e territorio": 1,
    "Concessioni ed autorizzazioni": 3,
    "Hobbistica": 2,
    "Servizio mensa": 1,
    "Polizia": 10,
    "Matematica, fisica e scienze naturali": 1,
    "Risorse-Umane": 6,
    "Energia": 1,
    "Qualità": 3,
    "Funzionamento interno": 2,
    "Comune": 33,
    "Storia, filosofia, religione": 6,
    "Fotografia-pittura-scultura-disegno-e-fumetti": 2,
    "Rifiuti-ed-igiene-urbana": 2,
    "Orario e chiusura degli uffici": 1,
    "Teatro": 3,
    "Letteratura-poesia-e-intrattenimento": 1,
    "Fotografia": 9,
    "Sanita-e-servizi-sociali": 5,
    "Scienza e tecnologie": 3,
    "Piani e programmi": 4,
    "Medicina, salute e benessere": 2,
    "Cinema": 1,
    "Agricoltura": 2,
    "Anagrafe": 1,
    "Nei-panni-del-cittadino": 33,
    "Tasse, imposte e tariffe": 1,
    "Commercio fisso e ambulante": 2,
    "Contributi": 1,
    "Beni comuni": 1,
    "Associazioni-e-volontariato": 1,
    "Letteratura, poesia e intrattenimento": 9,
    "Attivita-culturali-e-ricreative": 6,
    "Attivita-economiche": 8,
    "Musica": 5,
    "Acquisti e vendite di immobili": 2,
    "Attività culturali e ricreative": 7,
    "Acqua, aria, suolo e sottosuolo": 1,
    "Servizi funerari e cimiteriali": 3,
    "Stato civile": 1
}
```