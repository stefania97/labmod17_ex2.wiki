### Modellazione delle gambe d'appoggio

* creo un box 3x50x3 diviso in 17 segmenti (50/3)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.%20creo%20box%2017.png)
* seleziono gli edges perimetrali e applico il comando **Chamfer** per smussare leggermente gli spigoli
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.0%20chamfer%20angoli.png)

# *Per creare il foro nella parte superiore, scelgo un modo alternativo alle operazioni booleane:
* clicco su polygon e seleziono la seconda faccia partendo dall'alto
* clicco su **Tassellate** (pannello di destra) in modo da dividere la faccia in 4 quadranti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.1%20tassellate.png)
* seleziono i vertici di una delle due diagonali e clicco su **Connect** (pannello di destra) poi ripeto il procedimento con i vertici dell'altra diagonale
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.2%20incrocio%20vertici.png)
* seleziono il vetrice centrale e clicco su **Chamfer** (pannello di destra) creando una sorta di cerchio
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.3%20chamfer.png)
* clicco su edges e seleziono a due a due gli edge appena creati (vedi figura) e poi clicco su **Conncet** impostando a 4 il numero di segmenti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.4%20conncect.png)
* torno su vertici e seleziono quelli centrali che compongono il cerchio e applico il modificatore **Spherify** in modo da ottenere un cerchio perfetto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.5%20spherify.png)


* elimino la faccia (polygon) superiore del box
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.6%20elimino%20polygon%20top.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.7%20risultato%20eliminaizone.png)
* con il comando **Shell** do un leggero spessore ai lati e al foro
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.8%20shell.png)


# Creo il nesso che permette l'incastro con gli altri pezzi
* seleziono gli edges della quartultima faccia a partire dal basso e clicco su **Connect** diverse volte fino a creare una griglia come in foto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.%20connect.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.1%20connect2.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.3%20connect3.png)
* seleziono gli edge in mezzo come in figura e li estrudo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.4%20seleziono%20edges%20da%20estrudere.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.5%20estrudo.png)
* inserisco un loop e creo un foro con il metodo utilizzato prima*
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.6%20inserisco%20loop.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.8%20risultato%20foro.png)
* seleziono gli edges estrusi ad eccezione di quelli che compongono il cerchio del foro e con il comando **scala+shift** creo un leggero spessore
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.9%20seleziono%20edges%20per%20spessore.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.10%20risultato%20spessore.png)
* allineo i vertici inferiori modificando le coordinate dei singoli vertici
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.11%20aggiusto%20vertici.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.12%20risultato%20vertici.png)
* prima di procedere applico **Reset Xform**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.13%20resetxform.png)
* seleziono i polygon come in figura e li estrudo con **Extrude** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.14%20seleziono%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.15%20estrudo%20polygon.png)
* infine scalo leggermente verso l'interno
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.16%20scalo%20polygon.png)
* per ultimo do spessore al bordo con il comando **muovi+shift**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.17%20spessore%20al%20foro.png)


# Creo e assemblo la struttura delle gambe
* creo due copie della gamba (clone to element) con **muovi+shift** e le posiziono a 50 unità di distanza (l'ingombro complessivo del tavolo è 50x50x50)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3%20creo%20due%20copie.png)
* in entrambe elimino il quadrato laterale (polygon) adiacente al nesso e seleziono tutto il bordo 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.2%20elimino%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.3%20seleziono%20il%20bordo.png)
* uso il comando **Bridge** per creare una gamba di collegamento tra le due. Agli edge di quest'ultima applico **Chamfer** per smussare gli spigoli vivi
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.4%20bridge.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.4.2%20chamfer%20al%20bridge.png)
* nella terza copia elimino il nesso cancellando i polygon che lo compongono e la ruoto di 180°
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.5%20elimino%20incastro.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.6%20ruoto.png)
* anche in questo caso seleziono il bordo e lo estrudo di 50 unità
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.7%20seleziono%20bordo.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.8%20estrudo.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.9%20risultato%20estrusione.png)
* creo il foro che permette l'avvitamento con l'altra parte di gamba. Per farlo utilizzo il metodo visto prima*
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.10%20creo%20foro.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.11%20posiziono%20in%20corrispondenza.png)
* creo una copia con **muovi+shift** (clone to element) dell'elemento e lo posiziono a 50 unità di distanza
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.12%20quarta%20gamba.png)



### Modellazione della base d'appoggio del vetro

* creo un box 50x50x3 con 17 segmenti per lato
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4%20creo%20un%20piano%2017x17.png)
* seleziono i polygon centrali e li cancello
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.1%20seleziono%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.2%20elimino%20polygon.png)
* anche in questo caso seleziono gli edges perimetrali e smusso gli spigoli vivi con il comando **Chamfer**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.2.2%20arrotondo%20spigoli.png)
* creo una copia (clone to element) del nesso d'incastro e lo posiziono al centro di uno dei quattro quadrati agli angoli, poi ripeto l'operazione copiandolo in corrispondenza degli altri angoli
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.3%20clono%20incastro.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.4%20clonati%204%20incastri.png)
* seleziono il bordo dove è rimasto il vuoto e applico **Bridge** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.4.2.png)
* creo un box piccolino a cui faccio assumere la conformazione dei sostegni del vetro. Per farlo utilizzo gli swift loop, gli smoothing groups (polygon) e **MSmooth** (mesh smooth) insieme alle classiche operazioni scala e muovi. Infine ne faccio cinque copie (instance) e le posiziono correttamente
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.5%20sostegni%20vetro%20foto.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.5.1%20box%20per%20sostegni.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.5.2%20risultato%20sostegni%20vetro.png)
* creo un cilindro e lo posiziono sopra ai sostegni del vetro. Poi muovo i suoi edges e faccio in modo che aderisca alla forma del sostegno
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.6%20creo%20cilindro.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.7%20adatto%20cilindro.png)
* con il comando **Attach** unisco i cilindri, i sostegni del vetro e la struttura di sostegno superiore. Poi ruoto il tutto di 180° e lo posiziono sopra la struttura delle gambe
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.7.2%20ribalto%20il%20tutto.png)


### Modellazione del vetro
* creo un piano 50x50x3 che funge da vetro e lo posiziono correttamente
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.8%20creo%20un%20piano%2050x50.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.9%20posiziono%20il%20piano%20al%20posto%20giusto.png)
* rendo questo piano trasparente ciccando su di esso con il tasto destro --> object properties --> flaggo la casella "see throuh" attivabile cliccando sul pulsante "By object" a fianco
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.9.2%20rendo%20il%20piano%20trasparente.png)


### Modellazione dei piedi del tavolo 
* seleziono gli edges della parta inferiore del piede (quella a contatto con il pavimento) e clicco su **Conncect** fino ad ottenere una griglia come in foto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/5%20seleziono%20edges.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/5.1%20connect.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/5.1.2%20connect2.png)
* seleziono la faccia (polygon) più interna e applico **Estrudi** con un valore negativo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/5.2%20estrudi.png)
* seleziono la faccia estrusa e creo un foro con il solito metodo già visto*
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/5.3%20seleziono%20polygon%20per%20foro.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/5.3.2%20foro%20finito.png)
(dal momento che le gambe sono due copie e due instance devo ripetere questi procedimenti due volte)

STATO DEL MODELLO:
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/6%20tavolo%20finito.png)
(mancano ancora da modellare le viti)