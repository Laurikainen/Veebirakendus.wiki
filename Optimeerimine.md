<h3>Optimeerimise eelne seisund</h3>
<br>Google PageSpeed Insight:</br>
<img src="https://www.upload.ee/image/9258599/GooglePageSpeedDesktop.png">
<br>Pingdom:</br>
<img src="https://www.upload.ee/image/9253128/vrl3.png">
<h3>Pingdom Tools-i poolt soovitatud parandused:</h3>
<br>Proovisin kõiki soovitusi ka rakendada, sest nende kohta lähemalt uurides olid kõik olulised selleks, et lehe laadimiskiirust suurendada.</br>
<br>Compress components with gzip & Make favicon small and cacheable -> parandatud, muutis näitajat 5 punkti võrra paremaks</br>
<p>Selle saavutamiseks kirjutasin application.properties faili kolm rida, milleks olid: 
<br>server.compression.enabled=true</br>
<br>server.compression.min-response-size=1024</br>
<br>server.compression.mime-types=text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application/json</br></p>
<br>Use a Content Delivery Network (CDN), Add Expires headers & Use cookie-free domains -> osaliselt parandatud, muutis näitajat 3 punkti võrra paremaks</br>
<p>Selle saavutamiseks tegin omale kasutaja KeyCDN.com-i, millega pidin ühendama oma veebilehe ja siis loosin sellele zone, mille abil sai staatilistele failidele ligi, muutsin failide, mille faililaienditeks olid .js ja .css asukohad (src) ära ja html faile saaks samamoodi kasutada aga kuna oleks neile ligi pääsenud redirectiga, siis poleks see programmi kiiremaks teinud</p>
<h3>Optimeerimise järgne seisund</h3>
<br>Google PageSpeed Insight:</br>
<img src="https://www.upload.ee/image/9258594/pppp.png">
<br>Pingdom:</br>
<img src="https://www.upload.ee/image/9258597/baba.png">