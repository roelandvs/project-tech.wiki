## Scopes
De scope in JS bepaald tot welke variabelen je toegang hebt. Er zijn 3 verschillende scopes in Javascript: `global`, `local` en `block` scope. Variabelen die binnen een functie gedeclareerd zijn zijn niet beschikbaar voor de code buiten deze functie. Je hebt wel toegang tot variabele die in hogere scopes gedefineerd worden. 

Als er dus een functie genest binnen een andere functie, dan kan de geneste functie variabelen ophalen in de functie er boven en in de global scope. De block scope bestaat binnen een loop. Als je hier een `let` of `const` variabele declareert is deze alleen toegankelijk binnen de loop. Een `var` variabele is echter wel beschikbaar in de scope er boven.

## Global scope
Een variabel dat niet in een functie gedeclareerd is en beschikbaar overal in het bestand beschikbaar is staat in de global scope. Het is best-practice om deze scope schoon te houden en niet te veel in te declareren, om mogelijke bugs te voorkomen. In dit voorbeeld is de groet variabele overal in het document beschikbaar.

```JS
var groet = 'Hi, ik ben Roeland';

function begroet() {
  console.log(groet);
}

console.log(groet); //logs 'Hi, ik ben Roeland'
begroet(); //logs 'Hi, ik ben Roeland'
```

## Local/Function scope
Een local scope wordt gecreëerd zodra je een functie aanmaakt. Variabelen die binnen de functie gedeclareerd worden zijn alleen in de functie zichtbaar. Binnen een functie kun je nieuwe functies nesten. Binnen deze geneste functies zijn de variabelen van de eerste functie weel zichtbaar. 
```JS
var globalVariable = "This is global";

function createLocalScope() {
   var localVariable = "This variable is only visible inside the curly brackets of this function";
   console.log(nestLocalScope); //logs undefined

    function nestLocalScope() {
       var nestedLocalVariable;
       console.log(localVariable); //logs the value
    }
}
```

## Block scope
Een block scope bevindt zich binnen een loop of een if/else statement. Buiten een block scope zijn `let`/`const` variabelen niet zichtbaar, maar zijn var variabelen wel zichtbaar. Het is daarom handig om binnen block scopes alleen let en const te gebruiken.
```JS
var globalVariable = "This is global";

function createLocalScope() {
  var localVariable = "This variable is only visible inside this function";
}

for (let i=0; i<10; i++) {
  let blockVariable = "This let is only visible inside this block"
  var blockVariableTwo = "This var is visible outside this block"
}
```
<br/>

### Bronnen
Liew, Z. (2019, 16 januari). JavaScript Scope and Closures. Geraadpleegd op 21 juni 2020, van https://css-tricks.com/javascript-scope-closures/