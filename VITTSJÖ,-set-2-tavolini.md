# Modellazione del tavolo più piccolo

### Modellazione delle gambe 
* creo un box 3x50x3 diviso in 17 segmenti (50/3)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.%20creo%20box%2017.png)

###  *Per creare il foro nella parte superiore, scelgo un modo alternativo alle operazioni booleane:
* clicco su polygon e seleziono la seconda faccia partendo dall'alto
* clicco su **Tassellate** (pannello di destra) in modo da dividere la faccia in 4 quadranti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.1%20tassellate.png)
* seleziono i vertici di una delle due diagonali e clicco su **Connect** (pannello di destra) poi ripeto il procedimento con i vertici dell'altra diagonale
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.2%20incrocio%20vertici.png)
* seleziono il vetrice centrale e clicco su **Chamfer** (pannello di destra) creando una sorta di cerchio che alla fine andò ad arrotondare con il turbosmooth
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.3%20chamfer.png)

### Creo il nesso che permette l'incastro con gli altri pezzi
*seleziono il polygon in questione e lo estrudo prima di 0.2 e poi di 0.1
*elimino la faccia in evidenza e anche quelle inferiori
*seleziono gli edges e li scalo nelle tre direzioni in modo da rastremare l'incastro
*creo un foro con il metodo usato prima

### Modellazione della base d'appoggio del vetro
* creo un box 50x50x3 con 17 segmenti per lato
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4%20creo%20un%20piano%2017x17.png)
* seleziono i polygon centrali e li cancello
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.1%20seleziono%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.2%20elimino%20polygon.png)
* creo i nessi per l'incastro con il metodo usato prima


* rendo il vetro trasparente ciccando su di esso con il tasto destro --> object properties --> flaggo la casella "see throuh" attivabile cliccando sul pulsante "By object" a fianco
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/4.9.2%20rendo%20il%20piano%20trasparente.png)



# Modelli il tavolo più grande con gli stessi passaggi già visti 

### Modellazione della base d'appoggio del vetro
* creo un box 90x45 con 30 segmenti da un verso e 15 dall'altro
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10%20creo%20un%20piano%2090x45.png)
* seleziono le facce interne (polygons) e le elimino
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.1%20risultato%20cancellaizone.png)
* seleziono gli edges interni e applico **Bridge**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.2%20seleziono%20gli%20edges%20e%20bridge.png)
* applico **Chamfer** agli edges perimetrali e agli spigoli
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.3%20risultato%20chamfer.png)
* seleziono gli edges superiori dei quattro cubi agli spigoli e clicco su **Connect** diverse volte fino a formare una griglia come in figura
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.4%20conncect.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.4%20connect%20pi%C3%B9.png)
* estrudo gli edges centrali per formare il nesso che permette l'aggancio alla struttura della base
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.5%20estrudi%20nesso.png)
* ruoto il tutto di 180° e lo posiziono in corrispondenza della base
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/10.6%20capovolgo%20e%20posiziono%20base.png)

* copio il pezzettino sui cui poggia il vetro insieme al cilindro e ne faccio un gruppo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/11%20copio%20il%20possia%20vetro%20con%20il%20gommino.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/11.1%20ne%20faccio%20un%20gruppo.png)
* lo posiziono correttamente e ne faccio 5 copie (instance) che poi vado a collocare ai posti giusti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/11.2%20lo%20copio%20e%20lo%20posiziono.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/11.2%20risultato%20posizionamento.png)

### Creo il ripiano inferiore
* creo un box e lo posiziono in basso facendolo aderire ai cilindri che avevo creato
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/12%20creo%20un%20box%20per%20il%20ripiano%20di%20sotto%20e%20lo%20faccio%20aderire%20ai%20reggi%20ripiano.png)

### Creo il vetro superiore
* creo un box e lo rendo trasparente come prima e lo posiziono sopra facendolo aderire ai cilindri 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/13%20creo%20un%20box%20che%20%C3%A8%20il%20vetro%20di%20sorpa.png)


FINE
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/14%20fine1.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/14%20fine2.png)