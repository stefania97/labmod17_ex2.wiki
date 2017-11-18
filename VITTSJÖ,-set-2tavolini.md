### Modellazione del set di tavolini VITTSJÖ

### Modellazione delle gambe

# Creo il box principale
* creo un box 3x50x3
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.%20creo%20box.png)
* seleziono gli edge perimetrali e clicco su **Connect** poi scelgo il distanziamento e la posizione corretti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.1%20connect.png)

# Per creare il foro nella parte superiore, scelgo un modo alternativo alle operazioni booleane:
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

# Elimino la faccia superiore del box
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.7%20selziono%20polygon%20top.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.8%20cancello%20polygon%20top.png)

# Do spessore al tutto
* seleziono tutti gli edges presenti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.9%20seleziono%20tutti%20gli%20edges.png)
* con il comando **scala+shift** do un leggero spessore ai 4 lati
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.10%20sclalo%20gli%20edge%20(dare%20spessore).png)
* adesso seleziono il cerchio e con il comando **muovi+shift** do lo stesso spessore dato ai lati
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/1.11%20seleziono%20border%20e%20do%20spessore.png)


# Creo il nesso che permette l'incastro
* seleziono nuovamente gli edges perimetrali e clicco su **Connect** posizionando i nuovi loop nel posto giusto
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/2.%20conncet.png)






