<table>
  <tr>
    <th>Ülesanne</th>
    <th>Etapp</th> 
    <th>Punktid</th> 
  </tr>
  <tr>
    <td>Automaatteavitus</td>
    <td>4.</td> 
    <td>1p</td> 
  </tr>
  <tr>
    <td>Andmete surumine</td>
    <td>4.</td> 
    <td>3p</td> 
  </tr>
  <tr>
    <td>Otsingumootoritele optimeerimine</td>
    <td>4.</td> 
    <td>3p</td> 
  </tr>
  <tr>
    <td>AJAX kasutamine</td>
    <td>4.</td> 
    <td>3p</td> 
  </tr>
  <tr>
    <td>Võrguühenduseta kasutatav vähemalt osa funktsionaalsust</td>
    <td>4.</td> 
    <td>3p</td> 
  </tr>
</table>

<BR><B>Automaatteavitus</B> - Fail SendEmail, UserController, saadab teavituse kui pannakse uus profiilipilt</BR>
<BR><B>Otsingumootoritele optimiseerimine</B> - Peamine osa failis header.html</BR>
<BR><B>Andmete surumine</B> - See on tehtud failis UpdateController.java, update.js ja implementeeritud enamikes tavalistes HTML veebilehtedes, nagu näiteks main_page.html ja forum.html</BR>
<BR><B>Võrguühenduseta kasutatav vähemalt osa funktsionaalsust</B> - Failis IndexController.java, offline.js ja enamikes html lehekülgedes. (välja arvatud user.html, upload.html, google-i html leht ja login.html). Samuti tasub märkida, et userFallback mängib selles erilist rolli, kuna see on lehekülge laadivaks iframe-iks teistele lehtedele.

Võrguühenduseta kasutatav funktsionaalsus: Viimase viie minuti jooksul või peale sisse logimist läbitud veebilehtede laadimine ja nende vahel navigeerimine. Selle alla lähevad kõik navigeeritavad leheküljed peale üleslaadimise ning kasutaja lehekülje. Samuti on JavaScript abil lisatud veebilehe title-isse võrguühenduse puudumise korral lõppu märgis (offline) ning tagatud, et kasutajale näidatakse veebilehe puudumisel veateadet. 

</BR>
<BR><B>AJAX kasutamine</B> - AJAX-it kasutasime andmete surumist tehes, seega on funktsionaalsusega seotud kõik selles osas nimetatud failid. AJAX requeste saadetakse failis update.js.
Me tahtsime, et veebileht teavitaks kasutajat, juhul kui uus versioon veebilehest on kasutuse ajal välja tulnud. 

AJAX süsteem on selline: 
UpdateController.java genereerib uue ID iga käivitusega. Veebilehekülgedel on update.js, mis algul küsib UpdateController.java käest ID-d ja salvestab selle. Seejärel pollib ID-ga update.js UpdateController.java-t nii kaua, kuni see vastab. UpdateController aga võrdleb igas requestis ID-sid ning ainult siis, kui ID-d on erinevad, tagastab see tema enda ID. Kui peale esimest requesti update.js teeb eduka requesti, see tähendab, et ID muutus ja kasutajat teavitatakse, et veebilehte on uuendatud.</BR>

<BR><B>Kokku 13p</B></BR>

