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
    default />```

.