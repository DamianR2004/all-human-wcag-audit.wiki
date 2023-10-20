# Lighthouse Test # 


Ik heb de lighthouse test uitgevoerd op de website van Amac, dit heb ik gedaan omdat ik er zelf werk. Uit de test bleek dat de website een score van 66 kreeg op het gebied van accessibility. Dit waren de 9
errors

1: Geen gebruik van alt elementen
De website heeft op sommige img elementen geen alt zitten, bijvoorbeeld op sommige winkels en het 'premium reseller' plaatje. Dit zorgt ervoor dat mensen met screenreaders geen idee hebben wat er staat.
Dit is op te lossen door er tekst neer te zetten. 

voorbeeld: ```img alt="hallo"```

2: Iframe heeft geen titel
Een van de frames binnen de site heeft geen titel gekregen. dus mensen met een screenreader hebben wederom geen idee wat er nou staat. Dit is op te lossen door een titel erin te zetten. 

voorbeeld: ```<iframe title="hallo" src="#"></iframe>```

3: Links hebben geen naam
Ook is het zo dat er links van producten zijn die geen naam hebben gekregen. Dus voor de mensen met een screenreader is het weer niet mogelijk om te horen wat het is. En weer is dit op te lossen door ze namen te geven.

voorbeeld: ```<a href="#"(naam)=(waarde)"> </a>```

4: Niet mogelijk om in/uit te zoomen.
Ook is het niet mogelijk om in te zoomen. Dit komt omdat of maximum-scale kleiner is dan 5 of user-scalable=no. Dus voor slechtzienden is het niet toegankelijk. Dus is het mogelijk op te lossen door deze aan te passen.

voorbeeld:

```maximum-scale=6```
(deze staat nu nog op 1)

5:Contrast niet voldoende:
Daarnaast is het contrast op de website niet voldoende. Dit komt vooral door het gebruik van dunne zwarte lijnen en het gebruik van lichtgrijs op deze site. Aangezien grijs niet in de huisstijl zit is het mogelijk om dit aan te passen naar iets anders. 

voorbeeld: ```color:#000```

6: ID's niet uniek
Ook zijn de id's op deze site niet uniek. Dit kan ervoor zorgen dat sommige webbrowsers of programma's het niet ondersteunen en dat sommige elementen niet goed kan inladen. Dit is op te lossen door deze elementen een andere id te geven. 

voorbeeld: ```id="option-label-config_kleur-356-item-5708"```
           ```id="option-label-config_kleur-356-item-5709"```




7: Koppen zijn niet semantisch genoeg 
De koppen zijn ook niet semantisch, zo wordt er op sommige plekken alleen maar gebruik gemaakt van h4 en h6. Dit is op te lossen door classes toe te voegen of lagere h elementen te gebruiken.

voorbeeld:

```<h? id="XBAUFRU" style="text-align: center;"><span style="color: #ffffff;">iPhone 15 Pro</span></h4>```
```<h? id="hallo" style="text-align: center;"><span style="color: #ffffff;">Titanium.</span></h2>```


8: Lijsten bevatten niet alleen li elementen voor de lijst
Dit zorgt ervoor dat mensen met een screenreader niet de beste uitvoer krijgen die mogelijk is. Dit kan je aanpassen door de ul classes of een naam te geven.

voorbeeld:
```<ul class="hallo">```


9: Geen ondertiteling bij video
In de site zit een advertentie van de AirPods pro 2. Lighthouse zegt dat er subtitles bij moeten omdat het anders niet toegankelijk genoeg is voor slechthorende mensen. Het is aan te passen met het caption element maar ik denk zelf dat het niet hoeft omdat er alleen muziek op zit.

voorbeeld: 

```<track
    label="English"
    kind="subtitles"
    srclang="en"
    src="captions/vtt/sintel-en.vtt"
    default />
```

.

# Start with the keyboard # 

Eerst heb ik de keyboard test gedaan door middel van het tabben door de website. Met de tab test zijn er geen focus-borders in deze site, ik heb dit wel op andere websites geprobeerd en die deden het gewoon. Dus daar gaat het al snel fout. het enige wat ik te zien krijg is een kapot zoekmenu deze zorgt er waarschijnlijk ook voor dat er niks te zien is. De site probeert wel van element te wisselen aangezien er steeds dingen verschuiven, alleen dan zonder de focus box. Ik heb alle links proberen te tellen en het lijkt erop dat hij wel alles kan vinden. Hieronder heb ik een plaatje toegevoegd.  

<img width="1512" alt="Scherm­afbeelding 2023-10-17 om 14 05 36" src="https://github.com/DamianR2004/all-human-wcag-audit/assets/144007686/1ae2600b-3ebe-4fb9-ac2d-f635c874745b">



# Try it with a screen reader # 

Daarnaast heb ik ook nog een screenreader test uitgevoerd door middel van VoiceOver. Tot mijn verbazing werkte dit best goed. Zo werkte de header voor de helft ( alleen de winkelwagen en de inlogpagina werkten niet), een groot deel van de links werken ook en de footer zelfs helemaal. Maar ook hier waren er weer verschillende problemen namelijk:

1. De navbar werkt bijna niet

De navbar had veel problemen tijdens het lezen met de screenreader. Hij kon alleen de productgroep "Mac" lezen en de searchbar. De rest van de productgroepen kon hij niet zien/lezen.

2. Grootste problemen bij "Nieuw van Apple"

Bij deze categorie waren dan weer meer problemen, zo zitten er links in de witruimte verstopt. Dit zijn: vergelijken, winkelmand en favorieten. Voor mensen die normaal kunnen zien is dit geen probleem aangezien deze alleen verschijnt als er overheen gehoverd wordt. Maar voor slechtzienden is dit wel een probleem, de screenreader leest deze links op maar deze zijn niet te klikken. 

# Interactive elements en headings and landmarks # 

Hier heb nog even naar de heading binnen de site gekeken. Ook hier waren weer problemen omdat de website niet om volgorde werkt. Er zijn bijna geen h1 en h2 elementen te vinden, vooral h4 en h6. Dit zorgt er ook voor dat deze site geen goede semantische structuur heeft. 

# WCAG Audit presentatie # 

Hier heb ik mijn feedback van Tom over de WCAG Audit presentatie neergezet. Ik heb op de volgende 2 punten feedback gehad.

1. Gebruik van alt-test is niet altijd nodig

Als eerste punt binnen de lighthouse test heb ik benoemd dat er te weinig alt tekst wordt gebruikt binnen de website. Maar in sommige gevallen is dit niet nodig. Zo is er geen alt tekst bij een plaatje van het filiaal Rotterdam Lijnbaan. Dit is ook niet nodig aangezien er al een tekst onder staat waar het filiaal staat en het adres ervan. Dus zou het betekenen dat er 2 keer hetzelfde wordt opgenoemd en dat kan verwarrend zijn.

2. Iets meer informatie bij Headings en Landmarks

Tenslotte kan ik iets meer informatie opschrijven bij het stukje over de headings en landmarks. Daar heb ik nu nog iets te weinig neergezet dus dat ga ik nog even aanpassen.