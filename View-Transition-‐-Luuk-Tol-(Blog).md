
# [Bloem met ::view-transition](https://developer.mozilla.org/en-US/docs/Web/CSS/::view-transition)

## Introductie

Wat nou als je een coole animatie wil hebben tussen twee pagina's, in alleen CSS en HTML? BAM, daar heb je ::view-transition voor. Dit attribuut maakt het mogelijk om niet alleen cross-page, maar ook same-page view transitions te maken tussen elementen op je website. En het beste? Je hebt hier bijna geen JavaScript voor nodig!

Nadat we op school de kans kregen om naar het CSS Day congres (5 & 6 juni) te gaan, ben ik hier meer mee gaan experimenteren. Ik wilde een animatie maken tussen de homepage en een profielpagina, waarbij een bloem je hele scherm overneemt en dan switcht naar de nieuwe pagina. Dit is wat ik heb gemaakt:

![2025-05-2715-36-05-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/c7571003-09d8-405d-b965-583ff744fdda)

Of check het live: https://pleasurable-ui-jby7.onrender.com/

**Vet toch!**

## Uitleg

Als eerste was het belangrijk om te werken met ::view-transition-name. Dit is zodat ik tussen specifieke elementen kan transitionen, dus - van iets, naar iets.

**_Homepage:_**
* `<article class="gift-box" style="view-transition-name: card-{{ gift.id }};">`
Ik geef hier een view transtition mee voor een andere element, dit is niet belangrijk voor de view transition 'bloem', maar is wel nodig omdat het wordt gebruikt in de view transition.

* `<div class="flower" height="138" width="129" style="view-transition-name: flower;"></div>`
Dit is het belangrijkste! Dit is de bloem waarop de view transition gaat gebeuren.

**_Profile:_**

Dit is me allemaal gelukt dankzij [deze video](https://www.youtube.com/watch?v=Bq5GVrXO6jE&t=1668s) van Cyd, waarin ze uitleg geeft over view-transitions. Dus dikke shoutout naar Cyd! Goed, introductie klaar - tijd om uit te leggen hoe ik dit werkend heb gekregen!