### Modellazione delle gambe d'appoggio

* creo un box 3x50x3 diviso in 17 segmenti (50/3)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.%20creo%20box%2017.png)

# *Per creare il foro nella parte superiore, scelgo un modo alternativo alle operazioni booleane:
* clicco su polygon e seleziono la seconda faccia partendo dall'alto
* clicco su **Tassellate** (pannello di destra) in modo da dividere la faccia in 4 quadranti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.1%20tassellate.png)
* seleziono i vertici di una delle due diagonali e clicco su **Connect** (pannello di destra) poi ripeto il procedimento con i vertici dell'altra diagonale
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.2%20incrocio%20vertici.png)
* seleziono il vetrice centrale e clicco su **Chamfer** (pannello di destra) creando una sorta di cerchio
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.3%20chamfer.png)
* clicco su edges e seleziono a due a due gli edge appena creati e poi clicco su **Conncet** scegliendo 4 come numero di segmenti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.4%20connect.png)
* torno su vertici e seleziono quelli centrali che compongono il cerchio e applico il modificatore **Spherify** in modo da ottenere un cerchio perfetto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.5%20spherify.png)


* elimino la faccia superiore del box
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.6%20elimino%20polygon%20top.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.7%20risultato%20eliminaizone.png)
* do spessore al tutto selezionando tutti gli edges ad eccezione di quelli che compongono il cerchio del foro
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.8%20do%20spessore%20no%20foro.png)
* con il comando **scala+shift** do un leggero spessore ai 4 lati
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.9%20risultato%20spessore.png)
* adesso seleziono gli edges del cerchio e con il comando **muovi+shift** do lo stesso spessore dato ai lati
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.10%20spessore%20foro.png)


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
* seleziono le due parallele e clicco su **Attach** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.1%20attach.png)
* in entrambe elimino il quadrato laterale (polygon) adiacente al nesso e seleziono tutto il bordo 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.2%20elimino%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.3%20seleziono%20il%20bordo.png)
* applico il comando **Bridge** per creare un'asta di collegamento tra le due
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.4%20bridge.png)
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

* creo un box 50*50*3 con 17 segmenti per lato
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4%20creo%20un%20piano%2017x17.png)
* seleziono i polygon centrali e li cancello
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.1%20seleziono%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.2%20elimino%20polygon.png)
* seleziono il bordo dove è rimasto il vuoto e applico **Bridge** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.2.2%20bridge.png)
* creo una copia (clone to element) del nesso d'incastro e lo posiziono al centro di uno dei quattro quadrati agli angoli, poi ripeto l'operazione per gli altri angoli
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.3%20clono%20incastro.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.4%20clonati%204%20incastri.png)
* applico **Attach** tra i nessi e il box di base
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.5%20attach.png)

