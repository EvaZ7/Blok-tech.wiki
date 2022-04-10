# Component

## html, CSS en JavaScript

Ik ben voor mijn css een pre processor gaan gebruiken genaamd sass. Deze zetten sccs om naar css, erg handig vind ik zelf, zo kan ik namelijk heel makkelijk een child element in een parent zetten en variablen aanmaken. Verder is het stukje javascript wat invloed heeft over de styling van mijn applicatie is gerelateerd aan het hamburgermenu, namelijk het open en dichtklappen hiervan. Mijn html zit in de handlebars views, partials en layout. Hierbij heb ik 1 header die ik inlaad bij mijn home. De html zit verder in body's.

## Progressive enhancement :birthday:

In mijn applicatie heb ik progressive enhancement toegepast door als eerst een fallback font in te stellen in mijn css. Ik gebruik namelijk voor mijn applicatie een specifiek fonts dat wordt ingeladen, stel een browser of device support deze niet dan wordt er gebruik gemaakt van het fallback font.

Verder heb ik voor mijn applicatie mijn media queries zo ingesteld dat het het in en uit zoomen op devices mogelijk is. Als ik namelijk verdere attributen hieraan zou toevogen is dit in en uit zoomen op devices niet meer mogelijk (Tse, 2017). Dit kan natuurlijk niet en op deze manier sluit je ook een hoop mensen uit.

Tot slot heb ik als JavaScript disabled is voor bepaalde browsers ervoor gezorgt dat het hamburgermenu nog steeds bereikbaar is door een _<noscript>_ tag toe te voegen met daarin een menu dat wel uitgeklapt blijft mocht JavaScript uitstaan. Deze heb ik zo gemaakt met css dat hij niet nog eens extra zichtbaar naast het menu op de desktop version dat al standaard uitgeklapt is.

[[https://github.com/EvaZ7/Blok-tech/blob/d2580586a53f2fce6565bd7c409c07c94cd449b6/static/media/enhancement.png]]
(Tse, 2017)
