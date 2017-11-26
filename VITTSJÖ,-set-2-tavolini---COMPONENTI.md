![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/componenti.png)

tutti i componenti sono realizzati nelle dimensioni reali approssimate 

## Componente 122158
* creo una una spirale (Helix) dal menu Object Type -> Splines (l'elica deve avere lo stesso parametro in Radius 1 e Radius 2) 
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/1%20creo%20una%20spirale.png)
* la estrudo leggermente con il modificatore **Extrude** tenendo conto che spessore della filettatura sarà dato dagli spazi vuoti
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/2%20estrudo.png)
* seleziono gli edges dell'ultima faccia e di quella subito sopra a questa e le unisco con il comando **Bridge** poi ripeto lo stesso con gli edges della prima faccia in alto e quella subito sotto ad essa
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/3%20bridge%20edges%20sotto.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/4%20bridge%20edges%20sopra.png)
* vado adesso su border e seleziono il contorno della spirale deselezionando l'edge del bridge che ho appena creato
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/5%20edit%20poly%20border%20deseleziono%20bridge.png)
* clicco nuovamente su **Bridge**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/6%20bridge.png)
* vado su polygon e inverto le facce con il comando **Flip** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/7%20polygon.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/7.2%20polygon%20flip.png)
* deseleziono le prime due facce e le ultime due
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/7.3%20polygon%20deseleziono.png)
* applico il comando **Bevel**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/8%20bevel.png)
* seleziono il bordo superiore e lo allineo all'asse z (dal pannello di destra) poi ripeto l'operazione con il bordo inferiore
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/9%20allineo%20asse%20z.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/9.2%20allineo%20z.png)

* creo un cilindro con 40 sides (che poi andrò ad estrudere)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/10%20creo%20cilindro.png)
* andando su polygons creo un leggero **Inset** (pannello di destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/11%20inset.png)
* seleziono entrambi i vertici in maniera alternata (vedi figura)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/12%20seleziono%20vertici.png)
* scalo i vertici selezionati verso l'esterno facendo attenzione ad aver impostato "World" come modalità di scalatura (in altro accanto all'icona scala)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/13%20scalo%20verso%20l'esterno.png)
* su polygon creo un altro **Inset**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/14%20inset.png)
* applico **Bevel**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/15%20bevel.png)
* andando su vertex seleziono i vertici sopra e sotto al centro e clicco su **Connect **(bisogna selezionare prima i due sopra e dopo i due sotto, non tutti e 4 insieme)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/16%20conncet%20vertici.png)
* andando su edges seleziono quelli appena creati e clicco su **Connect** in modo da formare un rettangolo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/17%20connect%20edges.png)
* su polygons clicco il rettangolo e lo estrudo in negativo creando la rientranza della vite
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/18%20estrudo%20rettangolo.png)
* posiziono la parte superiore sulla base e clicco su **attach**in modo da formare un unico elemento
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/19%20posiziono%20e%20attach.png)
* seleziono il bordo inferiore e clicco su **Cap** (pannello a destra)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/20%20border%20inferiore.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/20.2%20cap%20inferiore.png)
* seleziono i poligon evidenziati in figura e nel pannello degli smoothing groups applico il massimo (32). Poi vado su element e seleziono la base e nel pannello smoothing groups applico il minimo (1)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/21%20smoothing%20groups.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/21.2%20smoothng%20nella%20base.png)

COMPONENTE FINITO
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/122158/22%20fine.png)


## Componente 107616
* apro il file precedente (**merge file**) e applico **Detach** tra i due elementi in modo da poter eliminare la testa della vite. Allungo la base scalandola in direzione z
* creo un cilindro
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/1.%20creo%20cilindro.png)
* seleziono gli edge superiori e applico **Chamfer**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/2.%20seleziono%20edge%20sopra.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/3.%20chamfer.png)
* seleziono i due edge evidenziati in figura e quelli adiacenti e applico **Connect** in modo da creare un rettangolo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/4.1%20conncect.png)
* seleziono ora gli edge perpendicolari al rettangolo formatosi e clicco **Connect**. Dopo andando su vertex sistemo la posizione dei vertici modificando le coordinate delle y
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/4.2%20conncect.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/4.4%20sposto%20vertici%20completo.png)
* seleziono gli edge superiori della croce e applico ancora **Connect** e faccio lo stesso con gli altri lati della croce
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/5%20connect%20interno.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/5.1%20connect%20interno.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/5.2%20connect%20interno%20fine.png)
* seleziono i polygon della croce più interna e li estrudo con valore negativo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/6.1%20estrudo%20polygon.png)

COMPONENTE FINITO
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/107616/fine.png)


## Componente 123723
* creo un'elica e ripeto i passaggi di prima per creare la filettatura
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/1.%20creo%20un'elica.png)
* seleziono il bordo inferiore e lo prolungo leggermente con **muovi+shift**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/2%20prolungo%20inferiore.png)
* seleziono i vertici inferiori e li allineo sia all'asse x che y (pannello di destra) in modo da fare la punta. Poi clicco su **Collapse** per unificarli in un unico vertice
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/3%20seleziono%20vertici%20inferiori.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/3.1%20faccio%20convertere%20in%20vertici.png)
* scalo il in direzione y
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/4%20scalo.png)
* creo un cilindro con 24 lati (sides)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/5%20creo%20cilindro%2024%20sides.png)
* seleziono gli edges superiori e applico **Chamfer**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/5.1%20selziono%20edges%20sopra.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/5.2%20chamfer.png)
* elimino le facce (polygons) inferiori evidenziate in figura
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/5.1%20selziono%20edges%20sopra.png)
* applico **Shell** per dare spessore
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/6%20shell.png)
* creo una croce nella parte superiore selezionando i vertici e cliccando **Connect**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/7%20creo%20croce.png)
* seleziono i polygons che compongono la croce e creo un **Inset**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/7.2%20inset%20croce.png)
* seleziono tutti i polyogn ad eccezione di quelli che compongono la croce e quelli subito vicini e applico **MSmooth**
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/8%20msmooth%20prima.png)
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/8.1%20risultsto%20msmooth.png)
* adesso seleziono l'inset della croce e lo estrudo con valore negativo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/9%20estrudo%20croce.png)
* posiziono la testa sopra alla base e clicco su **Attach** per unire i due elementi. Poi seleziono tutti i polygons e applico smoothing groups a 1.

COMPONENTE FINITO
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123723/10%20attcah%20e%20smoothing%20group.png)


## Componente 123741
* creo un piano con spessore minimo
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123741/1%20creo%20un%20piano.png)
* creo un cilindro
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123741/2%20creo%20un%20cilindro.png)
* clono il cilindro (instance) e li posiziono alla giusta distanza
![](https://github.com/stefania97/labmod17_ex2/blob/master/img/tutorial/componenti/123741/3%20clono%20il%20cilindro.png)
