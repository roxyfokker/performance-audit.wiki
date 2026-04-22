### $\color{#ff0400}{FAILED}$
***
insights:
* $\color{#ff0400}{Render-blocking requests}$ - est savings of 3,980 ms
> CSS of JavaScript bestanden worden geladen vóórdat de browser de pagina kan tekenen. De bezoeker ziet een wit scherm totdat die bestanden klaar zijn.

* $\color{#ff0400}{Document request latency}$ - est savings of 880 ms
> Het duurt lang voordat de server begint met het sturen van de eerste HTML.

* $\color{#ff0400}{Font display}$ - est savings of 1,130 ms
> Webfonts blokkeren de tekst op de pagina. Zolang het font niet geladen is, zie je óf lege ruimte of een tijdelijk vervangfont.

* $\color{#ff0400}{Improve image delivery}$ - est savings of 3,173 KiB
> Afbeeldingen zijn te groot en vertragen het laden

* $\color{#ff0400}{LCP breakdown}$ 
> Largest Contentful paint is het grootste element een hero afbeelding bijvoorbeeld 
> ?

* $\color{#ff0400}{LCP request discovery}$
> ?

* $\color{#ff0400}{Network dependency tree}$
> ?

* $\color{#ff0400}{use efficient cache lifetimes }$ - Est savings of 382KiB
> cache is het opslaan van iets op een plek die sneller berijkbaar is dan de orginele bron de brwoser vraagt een bestand op bij de server dat kost tijd dus je slaat het bestand lokaal op zodat je er bij het volgende bezoek makelijker bij kan niet weer via de server. als je dit niet doet moet je elke keer dat je een nieuwe pagina bezoekt alles opnieuw downloaden wat je website trager maakt 

* $\color{#ff0400}{Legacy Javascript}$ - est savings of 12 kib
> 

* $\color{#ff0400}{layout shift culprits}$
> terwijl de pagina de verschillende dingen aan het laden is verspringen ze op de pagina. tekst knoppen plaatsen. dit is vervelend voor de gebruiker. CLS cumulative layout shift heet dat. 
-> dit kun je voorkomen door afbeeldingen een explicite breedte en hoogte geven je kan ook webfonts met font-display swap laden om de tekstsprongen te voorkomen


* $\color{#ff0400}{3rd parties}$
> Scripts van Google Analytics, Facebook Pixel, chat-widgets etc. worden extern geladen en vertragen je pagina 

Diagnostics:
* $\color{#ff0400}{Reduce JavaScript execution time}$ - 2.8 s 
>  terwijl javascirpt word uitgevoerd kan er niks anders gebeuren je kan niet klikken en scrollen alles staat stil 

* $\color{#ff0400}{Minimize main-thread work}$ - 7.7 s
> de browser heeft een main thread voor alles html css javascript dit kost 7.7 s

* $\color{#ff0400}{Reduce unused CSS}$ - est savings of 37 KiB
> er is css in je bestand die niks doet op de website daar heb je niks aan

* $\color{#ff0400}{Reduce unused javascript}$ - est savings of 2,695 KiB
> je hebt javascript die niet word uitgeveord op je website 

* $\color{#ff0400}{page prevented back/foward cache restoration}$ - 1 failure reason 
> browsers kunnen paginas opslaan in het geheugen zodat je snel voor en achteruit kan navigeren er is een reden dat dit faalt 

* $\color{#ff0400}{image elements do not have explicit width and hight }$
>  de afbeeldingen hebben geen specifieke breedte en hoogte 

* $\color{#ff0400}{minify CSS}$ - est savings of 6 KiB
> er zijn spaties enters en comments in je css bestand als je ze weg haalt is het sneller 

* $\color{#ff0400}{avoid enormous network payloads}$ - total size was 5,733 KiB
> de paginas zijn zo groot. heo groter hoe trager en hoe meer het van je databundel vragt

* $\color{#ff0400}{user timing marks and measures}$ - 5 user timings
> ?


### $\color{#00ff00}{Passed audits}$
*** 
* $\color{#00ff00}{Optimize DOM size }$
> de dom is niet te groot 

* $\color{#00ff00}{Duplicated javascript }$
> er is geen dubbele javascript aanwezig

* $\color{#00ff00}{Forced reflow }$
> ?

* $\color{#00ff00}{INP breakdown}$
> ?

* $\color{#00ff00}{Modern HTTP}$
> je gebruikt http/2 of http/3 waardoor meerdere bestanden tegelijk geladen kunnen worden

* $\color{#00ff00}{Optimize viewport for mobile }$
> je hebt de jusite viewport meta-tag ingesteld daardoor schaald de pagina op de juiste manier voor mobile schermen 

* $\color{#00ff00}{Minify JavaScript}$
> er zijn geen spaties enters en commentaar in je javasrcript bestand

* $\color{#00ff00}{Avoid non-composited animations}$
> animaties gebruiken transform en apacity in plaats van layour properties zoals top en left 


### Verschillen

De performance score op desktop is beter dan op mobile, op mobile moet de pagina heel lang laden. De LCP is op mobile 21,4 seconden en op desktop 4,5 seconden.
Ze hebben op deze website geen responsive images gebruikt, waardoor er hele grote afbeeldingen op mobile worden geladen.
Ook wordt er veel JavaScript gebruikt waar een mobiel apparaat langer over doet om uit te voeren. Op mobile duurt dit 2 seconden, terwijl het op desktop maar 0,6 seconden duurt.


Mobile
<img width="797" height="397" alt="image" src="https://github.com/user-attachments/assets/0b87915b-27ff-4479-a8db-d0a6d6b73d36" />
<img width="911" height="346" alt="image" src="https://github.com/user-attachments/assets/2c05df2d-741e-4586-819f-21244ca15c2c" />
<img width="873" height="242" alt="image" src="https://github.com/user-attachments/assets/9a9b3380-3ad5-43f5-9432-4d32fe141f7f" />
<img width="875" height="682" alt="image" src="https://github.com/user-attachments/assets/68cf7293-effd-4db2-88b0-24f84eff6fe0" />
<img width="885" height="622" alt="image" src="https://github.com/user-attachments/assets/2b49092e-ec81-485c-a203-4804984781be" />
<img width="885" height="515" alt="image" src="https://github.com/user-attachments/assets/b0b11c66-38e7-42d8-9e68-e7dd63e170ef" />

Desktop
<img width="785" height="427" alt="image" src="https://github.com/user-attachments/assets/407ad5ab-9122-49a4-8ac3-a2dcd4374cd7" />
<img width="903" height="356" alt="image" src="https://github.com/user-attachments/assets/3948cd9e-5c3c-4112-970a-9d689700ca69" />
<img width="890" height="243" alt="image" src="https://github.com/user-attachments/assets/85fe3e8f-81d9-4dc8-9bef-8f264dc6dc51" />
<img width="900" height="641" alt="image" src="https://github.com/user-attachments/assets/19cb0f3f-4356-4ba5-9d35-0a71763960dd" />
<img width="881" height="516" alt="image" src="https://github.com/user-attachments/assets/eae3211d-6141-4346-9f06-6384d6b22b65" />
<img width="881" height="681" alt="image" src="https://github.com/user-attachments/assets/4bd4f161-aa18-4da5-a344-6f7f0879c016" />

