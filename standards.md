# Coding Standards

Ik heb zelf een aantal coding standarts waar ik me aan hou, hieronder wat extra toelichting bij een aantal daarvan.

## Comments

Ik gebruik graag comments in mijn code, zo weet ik wat het precies doet en kan ik dit ook later makkelijk terug vinden en/of aanpassen, erg handig vooral als documenten erg lang en groot zijn. Dit gebruik ik in al mijn code (behalve markdown uiteraard) van html tot css.

## Betekenisvolle variablen

Als ik een variable declareer dan geefik deze uiteraard een betekenisvolle naam. Ik gebruik hiervoor camelcase om variablen nof duidelijker aan te geven. Een betekenisvolle naam betekent voor mij dat de naam moet aangeven waar het voor is, wat het uitvoert of waar het vandaan komt. De variable moeten ook aan de eis voldoen dat de namen uitspreekbaar zijn, dus geen tekens of cijfers bevatten maar gewone tekst die op deze manier makkelijk terug te vinden is (Chandak, 2021).

❌  
```sh 
const 3@header = ...
```

✅
```sh 
const headerLogin = ...
```

## Variablen in css

Zelf vind ik het erg handig om variablen te declareren in css. Dit doe ik voor onder andere fonts en kleuren. Zo kan ik makkelijk deze toepassen maar ook erg makkelijk aanpassen als ik toch van gedachte mocht veranderen over de styling. b.v. als ik een kleur achteraf wil aanpassen dan veranderd overal waar ik die variable heb gedeclareerd de kleur.

## Resizen in css

In mijn code resize in standaard onderaan. Dit die ik met _@media_. Zo kan ik dit altijd makkelijk aanpassen als ik dat zou willen.

## Sluiten functies

Ik sluit een functie in javascript altijd op eeen lege regel. Dit maakt het voor mij erg makkelijk om zo verschillende functies uit elkaar te houden. daarnaast is het volgens McDermott (z.d.) ook erg handig mocht iemand, of jij zelf, later nog wat willen toevogen aan de functie dan kan dit ook veel gemakkelijker dit wordt ook wel het _Open/Closed principle (OCP)_ genoemd.

[[https://github.com/EvaZ7/Blok-tech/blob/8765c64331e7ca6edc57dad1349cd68b9d6d043f/static/media/openclosedprinciple.png]]
