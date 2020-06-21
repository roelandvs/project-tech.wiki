## Hoisting
Wanneer Javascript al je code compileert worden alle variabele declarations met var naar de top van hun functional / local scope "verplaatst" of naar de top van de global scope als ze daar gedeclareerd worden. Function declaraties worden ook naar de top "verplaatst", maar deze gaan helemaal naar boven, dus zitten boven alle variabele. 

De variabele en de functies worden niet echt in het bestand verplaatst. Hoisting in Javascript bestaat uit twee fases:
- `Creation Phase`
- `Execution Phase`

### Creation Phase
Tijdens de Creation Phase scant JS globaal het bestand. Hierbij worden alle variabelen en functie declarations opgeslagen en wordt er ruimte in het geheugen gereserveerd om de waardes van de variabelen en function op te slaan. Tijdens de creation phase worden er dus nog geen waardes van variabelen opgeslagen, en zijn deze dus nog `undefined`.
```JS
console.log(myName); //logs undefined

var myName = "Roeland";
```
Hier is dus te zien dat de naam van de variabele wel al bekend is, aangezien je niet een error terug krijgt met not defined. Hier is alleen de waarde van de variabele myName nog niet bekend.
<br/>  

### Execution Phase 
Tijdens de Execution Phase leest Javascript het bestand regel voor regel. Hier worden dus ook de waardes pas toegekend aan de variabelen en worden de functies pas uitgelezen (als ze aangeroepen worden).

### Onderscheid verschillende variabelen
Alle variabelen worden gehoisd. In feite worden `var`, `let`, `const`, `function` and `class declarations gehoisd. Er zijn zit wel onderscheid tussen de verschillende variabelen. var en let kunnen worden geïnitialiseerd zonder een waarde, terwijl const een reference error geeft als je probeert er een declareert zonder er tegelijkertijd een waarde aan toe te wijzen.

Met `var` kun je de variabelen loggen in de console voordat hij gedeclareerd is, en dan zou je `undefined` terug krijgen. Met `let` zal je een reference error krijgen. Bij `let` wordt de waarde namelijk niet gelijk gesteld aan undefined als hij gedeclareerd wordt. Hij krijgt pas waarde als je er een waarde aan toe kent. Een voordeel hier van is dat het pollution of the global scope vermeid. 

```JS
console.log(myName); //returns undefined
console.log(myAge); //returns reference error

var myName = "Roeland";
let myAge = "20";
```

<br/>

### Bronnen
Sandhu, S. (2020, 5 juni). What is Hoisting in JavaScript? - JavaScript In Plain English. Geraadpleegd op 21 juni 2020, van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1

Ruzicka, V. (2018, 9 februari). Javascript hoisting, var, let and const variables. Geraadpleegd op 21 juni 2020, van https://www.vojtechruzicka.com/javascript-hoisting-var-let-const-variables/
