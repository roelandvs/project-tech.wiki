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

#### Accessibility

#### Portability

#### Modularity

#### Site Performance

<br/>
  
### Bronnen
Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Geraadpleegd op 13 mei 2020, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

Dubay, F. (2018, 7 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 21 mei 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/