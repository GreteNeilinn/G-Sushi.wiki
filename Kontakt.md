### Seotu selle osaga:
Failid, mis on seotud selle osaga:
* kontakt.html
* stiilkont.css
### Asukoht ja Google Maps
Kontakti osas olen lisanud aktiivse ja liikuva Google Mapsi pildi. Sellel saab lisada kasutades `iframe`.
```
<div class="#">
    <h2>ASUKOHT</h2>
        <div class="#">
	    <p>"Soovitud asukoht"</p>
	    <p><iframe src="lisa siia link kaardist" width="600" height="450" frameborder="0" style="border:0;"allowfullscreen="" aria-hidden="false" tabindex="0"></iframe></p>
	</div>
</div>
```
### Aktiivsed ikoonid
Et te lehekülg veidi atraktiivsemaks, lisasin aktiivsed Instagram'i, Messenger'i ja facebook'i ikoonid. Need ikoonid võib ise teha, aga ka internetis alla laadida, aga tuleb jälgida, milliseid võib kasutada. Mul olid need ikoonid juba varasemalt olemas, seega kasutasin neid. 
```
<ul class="social-icons">
    <li><a href="instagrami link"><img src='pildi asukoht kaustas ja pildi nimi' /></a></li>
    <li><a href="facebooki link"><img src='pildi asukoht kaustas ja nimi' /></a></li>
    <li><a href="messengeri link"><img src='pildi asukoht kaustas ja nimi' /></a></li>
</ul>
```