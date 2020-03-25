## Topic: Use helmet to set http headers

Ik heb gekozen voor het topic: Gebruik helmet om http headers te zetten(Security).
Hier heb ik voor gekozen omdat ik het onderwerp security op zichzelf al interessant vindt. Wat kunnen mensen met kwade bedoelingen doen en wat kun jij hier als developer tegen doen?

## Helmet
Helmet.js is een nuttige Node.js-module die ons helpt bij het beveiligen van HTTP-headers die door de Express-apps worden getoond. HTTP-headers zijn een belangrijk onderdeel van het HTTP-protocol, maar zijn over het algemeen transparant vanuit het perspectief van de eindgebruiker. De headers bieden belangrijke metadata over het HTTP-verzoek of antwoord, zodat de client en server aanvullende informatie kunnen verzenden.//
Een populaire manier waarop Express-apps informatie lekken, is via de X-Powered-By-header. Deze header informeert de browser welke serverleverancier en versie er wordt gebruikt. Standaard toont Express de X-Powered-By-header en lekt Express meestal zonder versienummer. Hackers verwijzen doorgaans naar deze informatie met een lijst van openbaar gemaakte bekende kwetsbaarheden, waardoor uw app een belangrijk doelwit is.

Helmet kun je installeren: `npm install helmet --save `


