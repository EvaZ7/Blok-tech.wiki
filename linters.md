# Linters

Ik heb voor mijn project gekozen voor 2 verschillende linters en een formatter die mij helpen betere code te schrijven.

## Mijn linters

De eerste linter die ik heb uitgekozen is **ESLint**. Ik heb deze gekozen omdat ik hiermee heel makkelijk fouten in mijn JavaScript kan inzien, zo geeft ESLint extra toelichting bij de fouten over waarom dit een fout is en hoe ik dit het beste kan oplossen.

[[https://github.com/EvaZ7/Blok-tech/blob/8b591a0dea8b215585d1681b43a03d4481e78d0a/static/media/eslinticon.png]]
(ESLint, z.d.)

Ik heb ook gekeken naar een andere linter genaamd **Stylelint**. Dit is een linter voor css. Ik vind allen de de output hiervan niet heel erg handig, het wordt namelijk niet direct aangegeven in het document zelf waardoor ik steeds heen en weer zou moeten gaan tussen mijn css en dit (Stylelint, z.d.). Daarnaast werkt mijn huidige linter ook op css files.

[[https://github.com/EvaZ7/Blok-tech/blob/649d686aa2c490fa5b3d513a54fcf76371ede403/static/media/stylelinticon.png]]
(Stylelint, z.d.)

De tweede linter die ik heb geïnstalleerd is **markdownlint**. Ik heb deze gekozen zodat ik mijn mijn wiki netter kan opmaken en mijn mijn README. Zo geeft markdownlint aan waar fouten zitten door deze geel te onderlijnen en kan ik een quick fix uitvoeren hiervoor. Net als ESLint geeft markdownlint ook aan wat de gemaakte fout inhoud.

[[https://github.com/EvaZ7/Blok-tech/blob/8b591a0dea8b215585d1681b43a03d4481e78d0a/static/media/markdownicon.png]]
(Markdownlint, z.d.)

## Formatter

[[https://github.com/EvaZ7/Blok-tech/blob/8b591a0dea8b215585d1681b43a03d4481e78d0a/static/media/vsicon.png]]
(앤, 2019)

Als formatter heb ik gekozen voor **Prettier**. Ik heb hiervoor gekozen omdat hij niet alleen de vaakst gebruikte formatter is maar hij werkt ook voor zowel mijn HTML, JavaScript, CSS als markdown. Erg makkelijk te gebruiken met het command:

```sh
npx prettier --write .
```

Ik heb ook nog gekeken naar een andere formatter genaamd **beautify** maar heb toch voor prettier gekozen aangezien deze meer stars en downloads heeft, daarnaast is beautify 5 jaar terug voor het laatst geupdate en prettier 3 maanden terug (Potter, z.d.).

_Je kan zeggen dat als ik prettier heb dat markdownlint dan basicly onnodig is... Ja achteraf, eigenlijk wel, maar ik vind het gewoon handiger om direct zelf mijn aanpassingen te maken en opmaak in te zien, daarnaast kan ik ook altijd achteraf nog prettier gebruiken. Dus een kwestie van personal preference._
