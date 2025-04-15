# Bakkerij Merks Website
Ik ga een performance audit doen op een website van een [bakker](https://www.bakkerijmerks.nl).

![Bakker Logo](https://static.wixstatic.com/media/b75c7a_63999bf66eb7477386b03e65d64bb7c2~mv2.jpg/v1/fill/w_1640,h_702,al_c,q_85,enc_avif,quality_auto/b75c7a_63999bf66eb7477386b03e65d64bb7c2~mv2.jpg)

## Lighthouse test

**Desktop**

<img width="845" alt="Screenshot 2025-04-15 at 10 17 47" src="https://github.com/user-attachments/assets/2c9cd547-20ae-4871-b124-6b2cd85b474d" />

**Mobile**

<img width="816" alt="Screenshot 2025-04-15 at 10 15 26" src="https://github.com/user-attachments/assets/45966b57-1b1d-47af-b717-fc60a96f27c8" />

_**Problemen**_
Er staat genoteerd dat de foto het grootste element is om in te laden (LCP). Dus dat dit wat tijd kan kosten om de website te laden (6 seconden). Er is gebruik gemaakt van "niet-gebruikte javascript". Dit komt mede dankzij het een Server side website is die wordt gehost uit Wix.

Ook zijn er problemen met de server laad tijd.

In de DOM zitten teveel elementen waardoor het laden van de pagina langer duurt.

**_Oplossingen_**
Een oplossing zou kunnen zijn om de image in de DOM te zetten en niet overbodig CSS te schrijven. Als je naar de HTML kijkt van de website zie je dat veel is ingeladen via stylesheets. Dit zou makkelijker kunnen.

Door de data in de server beter te ordenen kan je hiermee de server versnellen waardoor de data op de website sneller is.

**Verschillen Desktop en Mobile**
Het is zichtbaar dat de mobile slechter presteert dan de desktop versie. Er is vooral een verschil met de LCP. Deze laad bij de mobiele versie 6 seconden langer dan de desktop.
