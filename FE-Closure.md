## Closure
Een closure wordt gemaakt wanneer een inner function toegang probeert te krijgen tot de scope van zijn buitenste functie. Closures bestaan uit de eigen scope, de scope van alle parents en de global scope. Je kan dus wel van inner function bij de variabelen van de functies er boven, maar andersom werkt het niet. 

```JS
var varOne = "global"; //global scope
console.log(varThree); //logs error

function scopeOne() { //local scope
   var varTwo = "local";

   function scopeTwo() { //nested local scope
      var varThree = "nested local"; //local scope
      console.log(varOne); //logs global
  }
}
```

### Bronnen
Ahmed, H. (2017, 15 februari). Understanding Scope in JavaScript. Geraadpleegd op 21 juni 2020, van https://scotch.io/tutorials/understanding-scope-in-javascript#toc-closures