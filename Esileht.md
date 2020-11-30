## Ülevaade:

Failid, mis seotud esilehega on järgmised:
* esilehtSVG.html
* stiilSVG.css
* pealkiriSVG.js

Esileht koosneb peamiselt SVG-dest, mis on vektoritest koosnevad pildid. Kasutasin SVG-sid, kuna tavaliste piltide puhul nende suurendamine või kahandamine vähendab nende kvaliteeti, mis SVG-de puhul ei kehti. Kasutatud SVG-d pärinevad leheküljelt https://freesvg.org/ , kus on lubatud neid pilte tasuta kasutada.

## Javascript

Javascript ei ole otseselt veebilehe koodi implementeeritud, aga ma kasutasin seda pealkirja tähtede mõõtmete saamiseks.

## Pealkirja animatsioon

Pealkirja animatsioon töötab stroke-dasharray ja stroke-dashoffset'i alusel. Stroke-dasharray jaoks vajalikud mõõtmed sain eelnevalt mainitud javascriptiga, mille ma käivitasin chrome-i console-is. Nimelt dasharray pikkuseks on terve tähe outline-i pikkus ning stroke-offset saab sama väärtuse, mis dasharray, liigutades vahe dashide vahe paremale niipalju, et tähe outline-i pole näha. Animatsiooniga, me muudame stroke-dashoffset talle antud väärtusest 0-ni, muutes tähe outline nähtavaks. Näide tähest G:
```css
#pealkiri path:nth-child(1){
	stroke-dasharray: 544px; /* Tähe outline-i pikkus ilma vahedeta */
	/* stroke-dasharray teeb - - - */
	stroke-dashoffset: 544px; /* Liigutab dash-i 544px vasakule, nii et tähe outline-i pole näha */
	/* Stroke-dasharray määrab kust algab dash array */
    animation: pealkiri-anim 2s ease forwards;
}
@keyframes pealkiri-anim{
    to{
        stroke-dashoffset: 0; /* dashoffset liigub üha paremale, muutes outline-i nähtavaks */
    }
}
``` 

Pealkiri on ka animeeritud sisu värviliseks muutma, peale outline-i animatsiooni. Selleks on kasutatud from{} ja to{}, kus alguses on sisu läbipaistev ja pärast heleroosa.

## Lendlevad sushid
 