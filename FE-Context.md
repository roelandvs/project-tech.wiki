## Context
Context in JavaScript is gerelateerd aan objecten. Het verwijst naar het object binnen de functie die wordt uitgevoerd. Als het niet binnen een object in een functie staat, dan gaat Javascript kijken of `this` refereert naar het `window` object, dus op de global scale.

Dit voorbeeld laat de `this` verwijzing op de global scale zien. [(Witkowski, 2017)](#Bronnen)

```JS
var a = 15;
console.log(this.a);
// => 15
console.log(window.a);
// => 15
```

Normaal gesproken wordt `this` binnen een object gebruikt. Hier zie je dus dat `this` zowel binnen als buiten een object gebruikt kan worden, en dat het verwijst naar het object staat waar het zich in bevindt.

```JS
var a = "A";
function windowScale () {
    return this.a;
}

var obj = {
    a: "AAA",
    method: function () {
        return this.a;
    }
};

console.log(windowScale()); // returns "A"
console.log(obj.method()); // returns "AAA"

```

### Bronnen

Witkowski, M. (2017, 6 oktober). The many faces of \`this\` in javascript. Geraadpleegd op 21 juni 2020, van https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e#:%7E:text=Context%20in%20JavaScript%20is%20related,the%20function%20is%20executing%20in.&text=this%20is%20determined%20by%20how%20a%20function%20is%20invoked