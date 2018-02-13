Inserisco 3 viste del detersivo su 3 plane all'interno dello spazio di lavoro. 
### COMPONENTE 1: TAPPO
Sono partita dal tappo nella modellazione del detersivo in modo da poter trattare entrambi come un elemento unico. Creo un cilindro con 8 lati, lo converto in EDITABLE POLY e inserisco degli SWIFT LOOP orizzontali in prossimità delle curve da creare. Utilizzo il comando SCALE per modificare le dimensioni della parte superiore. Modifico la topologia nel poligono all'estremità superiore (ha 8 lati): connetto i punti tramite CONNECT e CUT e ottengo 4 poligoni da 4 lati ciascuno. 
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/01.png)
Inserisco un valore di CREASE maggiore di 0 ma minore di 1 (in questo caso il turbosmooth non agisce sui lati selezionati) all'estremita superiore e inferiore, in modo tale che applicando l'algoritmo di suddivisione la forma rispetti il riferimento originale.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/02.png)
Elimino metà tappo: lo scelto di lavorare solo su metà detersivo in quanto simmetrico.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/03.png)

### COMPONENTE 2: CORPO DETERSIVO
Con SHIFT+MOVE creo un loop e lo colloco all'estremità inferiore del detersivo. Andrà successivamente modificato in riferimento alle forme della base. 
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/04.png)
Selezionando i vertici, li muovo (MOVE) fino a coprire le forme della base. Necessito di più punti: aggiungo un loop verticale (RING) e sposto i punti.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/05.png)
Modifico la forma del tappo che è stata modificata dall'aggiunta del loop con il comando SCALE.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/06.png)
Inserisco degli SWIFT LOOP orizzontali in modo da seguire le curve del detersivo sul lato front. 
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/08.png)
Sposto (MOVE) i punti anche sulla vista right.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/09.png)
Muovo i punti per ricreare la forma del foro, corrispondente al manico del detersivo.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/10.png)
Seleziono i poligoni corrispondenti al foro li elimino. Ora ho il modello con una semplice foratura senza spessore.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/11.png)
Seleziono il bordo e lo estrudo (EXTRUDE), lo porto il prossimità degli altri punti sul piano. Per avere la certezza che siano tutti allineati uso MAKE PLANAR sull'asse interessato.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/12.png)
Applicando il turbosmooth controllo che il foro abbia la forma desiderata.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/13.png)
Scalo (SCALE) il foro in superficie riferendomi alla foto dell'oggetto.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/15.png)
Muovo (MOVE) i punti sulla visione front per creare la forma del dettaglio (entrante) in superficie.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/16.png)
Selezioni i poligoni interni al dettaglio e con il comando BEVEL creo la stessa sagoma all'interno e spostata sull'asse z.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/17.png)
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/18.png)
Applico il TURBOSMOOTH per verificare l'effetto. Sono da apportare ancora delle modifiche a questo dettaglio affinche sia ![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/20.png)
Modifico la posizione dei punti con il comando MOVE affinchè il dettaglio ricalchi quello presente sull'immagine di riferimento.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/21.JPG)
Inserisco dei loop di supporto con SWIFT LOOP in modo da rendere più definita la rientranza.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/22.JPG)
Muovo nuovamente i punti del dettaglio con MOVE:la rientranza non è regolare, si allarga lungo alcune curve e diminiusce di grandezza in altre.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/23.JPG)
Muovendo i punti, controllo costantemente la visione laterale che deve risepttare la forma del detersivo.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/24.JPG)
Applico il TURBOSMOOTH con DISPLAY ISOLINE per controllare la topologia dell'oggetto. Applico nei modificatori anche SYMMETRY controllando che il PIVOT sia posizionato esattamente al centro dell'oggetto.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/25.JPG)
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/26.JPG)
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/27.JPG)
Selezionando il bordo inferiore, con il comando CAP creo un poligono. Inserisco degli INSET in modo da poter creare il fondo del detersivo. Infine selezioni i poligoni interessati e creo il bordo esterno con MOVE.
Successivamente modifico il poligono centrale in modo da avere solo poligoni con 4 lati.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/28.JPG)
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/29.JPG)
Inserisco dei loop sotto il tappo, uno di questi lo seleziono e con il comando SCALE creo una rientranza in modo da separarlo visivamente dal corpo del detersivo.
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/30.png)
Applico nuovamente il TURBOSMOOTH e la SYMMETRY per vedere l'oggetto finale. 
![](https://github.com/francescamaggioni/labmod17_ex1/blob/master/img/tutorial/31.png)

