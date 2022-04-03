# API

## Onderzoek

Een API staat voor Application Programming Interface. Het is een applicatie dat communiceert met een andere applicatie en op deze manier diensten en informatie uitwisseld. API kunnen ook gebruikt worden om coplexiteit te verminderen of het uitbreiden van een functionaliteit, zoals bijvoorbeeld widgets, een app gebruikt dan een API om aan te geven dat hij ook een widget heeft. Tot slot kan een API ook gebruikt worden voor beveiliging, zoals het beschermen van je locatie. Een app zal dan bijvoorbeeld eerst toestemming moeten vragen of het jouw locatie mag hebben (Simply Explained, 2019).

## Mijn API's

De API die ik graag in mijn applicatie wil verwerken is een tijd API. Deze geeft de huidige tijd weer, ik heb hiervoor gekozen omdat ik deze dan naast de tijd tijd hoelaat mensen opstaan in hun profiel kan weergeven.

Ik zat te twijfelen tussen 2 verschillende API's die ik hiervoor had gevonden namelijk "World Time API" (WorldTimeAPI, 2022) en "Time API" (TimeAPI, 2021). Ik heb uiteindelijk voor de "Time API" gekozen, deze gaf namelijk net iets meer nauwkeuriger de tijd weer en was wat minder gefocused op de tijdzone en regio (zie hieronder).

### Time API

```sh
{
  "year": 2020,
  "month": 12,
  "day": 13,
  "hour": 9,
  "minute": 30,
  "seconds": 17,
  "milliSeconds": 0,
  "dateTime": "2020-12-13T09:30:17",
  "date": "13/12/2020",
  "time": "09:30",
  "timeZone": "America/Los_Angeles",
  "dayOfWeek": "Sunday",
  "dstActive": false
}
```

### World Time API

```sh
{
  "abbreviation": "CEST",
  "client_ip": "217.123.51.119",
  "datetime": "2022-04-03T21:01:14.186140+02:00",
  "day_of_week": 0,
  "day_of_year": 93,
  "dst": true,
  "dst_from": "2022-03-27T01:00:00+00:00",
  "dst_offset": 3600,
  "dst_until": "2022-10-30T01:00:00+00:00",
  "raw_offset": 3600,
  "timezone": "Europe/Amsterdam",
  "unixtime": 1649012474,
  "utc_datetime": "2022-04-03T19:01:14.186140+00:00",
  "utc_offset": "+02:00",
  "week_number": 13
}
```

### Maar...

Toen ik verder ging zoeken naar API's ben ik een breakfast API tegengekomen die meer dan 12.000 recepten bevat om te koken en elke keer een nieuwe genereert als je hem refreshed (Sizova, 2022). Dit past perfect bij mijn applicatie en heb ik dus ook toegevoegd.

![](https://miro.medium.com/max/1400/1*Athda0ltBwyg5ank0WeAVw.png)
