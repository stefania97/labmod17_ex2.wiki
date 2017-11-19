### Modellazione delle gambe d'appoggio

* creo un box 3x50x3
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.%20creo%20box.png)
* seleziono gli edge perimetrali e clicco su **Connect** poi scelgo il distanziamento e la posizione corretti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.1%20connect.png)

# *Per creare il foro nella parte superiore, scelgo un modo alternativo alle operazioni booleane:
* clicco su polygon e seleziono la faccia che ho appena creato 
* nel pannello di destra clicco su **Tassellate** (pannello di destra) in modo da dividere la faccia in 4 quadranti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.2%20tassellate.png)
* seleziono i vertici di una delle due diagonali e clicco su **Connect** (pannello di destra) poi ripeto il procedimento con i vertici dell'altra diagonale
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.3%20conncet%20vertici.png)
* seleziono il vetrice centrale e clicco su **Chamfer** (pannello di destra) creando una sorta di cerchio
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.4%20champfer%20vertici.png)
* clicco su edges e seleziono a due a due gli edge appena creati e poi clicco su **Conncet** scegliendo 4 come numero di segmenti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.5%20connect%20edges.png)
* torno su vertici e seleziono quelli centrali che compongono il cerchio e infine applico il modificatore **Spherify** in modo da ottenere un cerchio perfetto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.6%20spherify.png)

* elimino la faccia superiore del box
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.7%20selziono%20polygon%20top.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.8%20cancello%20polygon%20top.png)

* do spessore al tutto selezionando tutti gli edges presenti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.9%20seleziono%20tutti%20gli%20edges.png)
* con il comando **scala+shift** do un leggero spessore ai 4 lati
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.10%20sclalo%20gli%20edge%20(dare%20spessore).png)
* adesso seleziono il cerchio e con il comando **muovi+shift** do lo stesso spessore dato ai lati
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.11%20seleziono%20border%20e%20do%20spessore.png)


# Creo il nesso che permette l'incastro con gli altri pezzi
* seleziono nuovamente gli edges perimetrali e clicco su **Connect** posizionando i nuovi loop nel posto giusto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.%20conncet.png)
* creo una griglia come in figura attraverso ripetute operazioni di **Connect**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.1%20connect%20multipli.png)
* seleziono polygon e cancello le facce della striscia in mezzo come in figura
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.2%20cancello%20polygon.png)
* estrudo gli edges con il comando **muovi+shift** come in figura
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.3%20estudo%20edges.png)
* creo un foro con il metodo utilizzato prima*

* seleziono gli edges estrusi e con il comando **scala+shift** creo un leggero spessore
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.4%20seleziono%20edges%20e%20scalo%20(dare%20spessore).png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.5%20effettospessore.png)
* allineo i vertici inferiori modificando le coordinate dei singoli vertici. Poi do spessore al bordo con il comando **muovi+shift**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.6%20allineo%20vertici.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.7%20do%20spessore%20al%20bordo.png)
* prima di procedere applico **Reset Xform**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.8%20reset%20x%20form.png)
* seleziono i polygon come in figura e li estrudo con **Extrude** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.9%20seleziono%20polygon%20ed%20estudo.png)
* infine scalo leggermente verso l'interno
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.10%20scalo%20l'estusione.png)

# Creo e assemblo la struttura portante
* creo una copia della gamba così fatta (copy) e la posiziono a 50 unità di distanza (l'ingombro complessivo del tavolo è 50x50x50)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.%20faccio%20la%20copia.png)
* le seleziono entrambe e clicco su **Attach** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.1%20attach.png)
* in entrambe le copie elimino il quadratino laterale (polygon) adiacente al nesso già precedentemente creato e seleziono tutto il bordo 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.2%20elimino%20polygon.png)
* applico il comando **Bridge** per creare una gamba di collegamento tra le due
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.4%20risultato%20bridge.png)
* andando su polygon seleziono una delle due gambe e ne faccio una copia con **muovi+shift** (clone to element) posizionandola a 50 unità di distanza 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.5%20copio%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.6%20risultato%20copio%20polygon.png)
* nella nuova copia elimino il nesso cancellando i polygon che lo compongono e sfrutto la griglia per poter creare la gamba di collegamento con le altre due (che quindi avrà già il giusto spessore)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.7%20elimino%20estrusione%20e%20seleziono%20polygon.png)
* estrudo le facce (polygon) evidenziate in figura di 50 unità
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.8%20estrudo%20poygon%2050.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.9%20risultato%20estrusione.png)
* creo il foro che permette l'avvitamento con l'altra gamba. Per farlo utilizzo il metodo visto prima*
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.10%20inizio%20a%20creare%20il%20buco.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.11%20creato%20il%20buco.png)
* creo una copia con **muovi+shift** (clone to element) dell'elemento e lo posiziono a 50 unità
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/3.12%20copy%20element.png)

### Modellazione della base d'appoggio del vetro

* creo un box 50*50*3 con 17 segmenti (50/3) 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4%20creo%20un%20piano%2017x17.png)
* seleziono i polygon centrali e li cancello
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.1%20seleziono%20i%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.2%20cancello%20i%20polygon.png)



