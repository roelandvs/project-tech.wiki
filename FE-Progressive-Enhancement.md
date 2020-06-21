# Progressive Enhancement Research
Progressive Enhancement summarized into one sentence is: the principle of starting with a rock-solid foundation and then adding enhancements to it if you know certain visiting user-agents can handle the improved experience. This means that you build from simplicity to complexity. This gives you a strong foundation to fall back on when you start using more complex features and gives almost all users access to your website and the ability to interact with it in a working matter. [(Dwyer, 2009)](#bronnen)

You accomplish this by building layers on top of each other in the correct order:
1. `HTML`: clean semantic HTML. This allows user to navigate properly through the content of your website.
2. `CSS`: This allows visual-based user to display the visual representation of the HTML content.
3. `JS`: This allows JS-capable users to use additional usabilities.  

<br/>  

> #### The PE strategy consists of the following core principles:
> - Basic content should be accessible to all web browsers
> - Basic functionality should be accessible to all web browsers
> - Sparse, semantic markup contains all content
> - Enhanced layout is provided by externally linked CSS
> - Enhanced behavior is provided by unobtrusive, externally linked JavaScript
> - End-user web browser preferences are respected
[(P. Dubay, 2018)](#bronnen)

### PE voorbeelden
#### Web Fonts
Web fonts look nice, but on big sites it can take a while for them to load. That's why you should always use a system font as a fallback.

#### Initial HTML
Sites are loaded with scripts. It could be done with multiple frameworks. You should not use these scripts to load initial content because these won't be visible until the scripts are loaded. It’s always good to consider loading initial content from HTML to provide a better user experience.

#### Feature checking
Some JS features aren't available in all browsers. Always check if the features you use are supported by multiple browsers before implementing them in your JS.

<br/>

### Benefits of PE
- `Accessibility`: Content is available for all users
- `Portability`: Cross-browser and cross-device support
- `Modularity`: Separated components makes site builds easier and more fault tolerant
- `Site Performance`: Improved perceived page loading times, which created a better UX

<br/>

# Mijn PE gebruik

## HTML
<img width="550" alt="Schermafbeelding 2020-06-21 om 19 01 12" src="https://user-images.githubusercontent.com/59770136/85230611-9fefbb00-b3f1-11ea-85a2-ed23d165083b.png">

<br/> 
<br/> 
Met alleen HTML heb je een kaal formulier dat opgedeeld is in meerdere fieldsets. Deze zijn met JS aparte stappen in het registreer proces. De input velden worden ook gecontroleerd (en sommige zijn verplicht) zodra de gebruiker op de "submit" knop klikt onderaan het formulier. Met alleen HTML is het dus eenvoudig mogelijk om een profiel aan te maken.

Verder wilde ik de "next" en "back" links liever onzichtbaar maken. Dit had ik gedaan door een `style="display: none;"` attribute toe te voegen. Dit heb ik later weer weg gehaald aangezien dit tegen separation of concerns in gaat.
<br/>
<br/>
<img width="507" alt="Schermafbeelding 2020-06-21 om 18 57 30" src="https://user-images.githubusercontent.com/59770136/85230522-13dd9380-b3f1-11ea-98bb-b5214cdbcf03.png">

<br/>

### HTML & CSS
<img width="550" alt="Schermafbeelding 2020-06-21 om 19 15 17" src="https://user-images.githubusercontent.com/59770136/85230930-96ffe900-b3f3-11ea-89cc-c52b351e9d36.png">
<br/>

Met CSS wordt de opmaak gedaan van het form. De UI/UX wordt aanzienlijk verbeterd. De input velden en knoppen worden een stuk aantrekkelijker en tonen duidelijker de functie en het belang van de knop. <br/>

<img width="200" alt="Schermafbeelding 2020-06-21 om 19 28 06" src="https://user-images.githubusercontent.com/59770136/85231170-5a34f180-b3f5-11ea-8a5f-7715fd14b65f.png"> <br/>

Ook weergeven de radio buttons hun waarde in de button zelf. Verder worden de "Next" en "Back" links onzichtbaar aangezien die geen nut hebben zonder JS.
<br/>

### HTML & CSS & JS
<img width="1440" alt="Schermafbeelding 2020-06-21 om 19 35 49" src="https://user-images.githubusercontent.com/59770136/85231348-9157d280-b3f6-11ea-97f7-134724fba087.png"> <br/>

Javascript voegt veel interactie toe. Ten eerste wordt het formulier in verschillende stappen opgedeeld om heet voor de gebruiker overzichtelijk en eenvoudig te houden. 
Elk input veld wordt nu per fieldset/stap gecontroleerd. Deze geeft ook duidelijk aan wat er verkeerd is aan het veld, en toont duidelijk om welk veld het gaat. 
Ten slotte komt er ook een progressie balk bovenaan het formulier te staan die aantoont hoe ver de gebruiker is in het registreer proces. 

### Bronnen
Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Geraadpleegd op 13 mei 2020, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

Dubay, F. (2018, 7 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 21 mei 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/