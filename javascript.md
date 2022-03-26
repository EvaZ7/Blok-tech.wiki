# Templating

Ik ben van plan om een templating engine te gaan gebruiken om zo mijn vercshillende partials in te kunnen laden en data vanuit de database in te kunnen laden. Dit wil ik graag gaan doen met de template-engine **Handlebars**, lees hier verder meer over bij het kopje templating.

## Onderzoek Scope

Een scope betekent waar en wanneer je toegang hebt tot variablen (GeeksforGeeks, 2021). Er zijn 2 definities van een scope:

1. Local scope: Je hebt alleen toegang tot de variablen in de local scope als je deze ook aanroept in de local scope.
2. Global scope: Je hebt alleen toegang tot alle variablen die buiten, dus in de global scope, zijn gedeclareerd.

Dit roept bij veel beginners met Javacript een hoop verwarring en errors op als ze dit concept niet snappen. Ik heb dit ook toegepast in mijn eigen Javascript.

## Hoisting

Een ander begrip wat nieuw voor mij was is hoisting. Dit is een concept in Javascript waarbij je een functie kan aanroepen nog voordat het gedeclareerd is (GeeksforGeeks, 2021). Dus je hoeft niet eerst bovenaan alle variablen te zetten voordat je functies gaat schrijven. Dit kan je natuurlijk alsnog doen, dit helpt namelijk wel met de netheid en het begrijp van jouw geschreven code.

Dit werkt:

```sh
function waveHand(moving){
    console.log(moving);
}
waveHand('waving');
__________________________
👋
```

Maar dit ook!:

```sh
waveHand('waving');
function waveHand(moving){
    console.log(moving);
}
__________________________
👋
```
