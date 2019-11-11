### Descripció
L'objectiu d'aquesta pràctica he estat extreure informació de la cotització borsària d'empreses que cotitzen a la borsa de Madrid. La informació s'ha extret del [lloc web de la borsa de Madrid](http://www.bolsamadrid.es/esp/aspx/Portada/Portada.aspx).
### Membres de l'equip
La pràctica s'ha realitzat en equip entre **Andrés Laverde Marín** i **Josep Ma Espasa Verdés**

### Fitxers del codi font
* **src/main.py:** Fitxer d'execució que inicia el procés de scraping
* **src/bolsaScraper.py:** Conté la implementació de la classe _BolsaScraper_ que, mitjançant els seus mètodes, genera la informació borsària sol.licitada i l'escriu al directori data
* **data:** Directori on s'escriuen tots els fitxers amb les dades borsàries sol.licitades. El nom del fitxer es correspon amb el _ticker_ borsàri operacional de l'empresa corresponent. El format dels fitxers és CSV (el separador decimal emprat és la coma i, per tant, el separador de columnes és el punt i coma) amb un encapçalament format per dues línies, una primera amb el nom de l'empresa i una segona amb l'etiqueta de les diferents columnes que es recullen les dades.
* **src/cache:** En aquesta carpeta guardem el diccionari on trobem la relació entre el ticker de l'empresa i el nom que apareix a la taula de la qual fem web scraping per extreure l'url.
* **src/drivers:** En aquesta carpeta el programa **bolsaScraper.py** busca els drivers perquè el programa és pogui executar de manera correcta en qualsevol sistema operatiu (el detecta automaticament).
* **images:** Conté les imatges descarregades de cada empresa consultada, aquesta ruta és guarda al csv, dintre d'unes de les línies de la capçalera.
 

* **images:** Directori on es guarden totes les imatges descarregades associades a cada cerca amb el web scraping.

### Recursos consultats
**Lawson, R.** (2015). _Web Scraping with Python_ (1a ed.). Birmingham: Packt Publishing Ltd.
