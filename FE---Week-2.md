# Chapter 13: JavaScript And The Browser

### Networks and the internet
A computer can use the internet to send bits to another computer. The computers on both ends must know what the bits are supposed to represent.

A _network protocol_ describes a style of communication over a network. For example HTTP (Hypertext Transfer Protocol) is a protocol which retrieves named resources. 

All internet devices speak TCP. For a TCP connection to work you need one computer that's waiting/listening and one computer that's talking. To be able to listen for different kinds of communication at the same time on a single machine, each listener has a number (called a port) associated with it. Most protocols specify which port should be used by default. 

### The Web
The `URL` (Uniform Resource Locator) you use to visit websites are built out of multiple parts. Take this link `http://eloquentjavascript.net/13_browser.html`. 
- `http://`: Tells us that this URL uses the HTTP protocol 
- `eloquentjavascript.net`: Tells us which server you are requesting
- `/13_browser.html`: Tells us which specific file from that server you are requesting

### HTML
The tags `<>` within HTML provide structure to the file. `<!doctype html>` tells the browser to interpret the file as modern HTML.

### In the sandbox
`Sandboxing` is isolating a programming environment so that the program can't do harm to the users or computers. The hard part with sandboxing is allowing the program enough room to give it useful functionalities but not too much to prevent the program from being dangerous.

### Compatibility and the browser wars
In the earlier days of the web and the browsers of the web there were a lot more bugs. In the earlier stages of the web the dominating browser often changed. The dominating browser, being that it was the biggest, would feel entitled to unilaterally invent new features. The other browsers couldn't keep up with al the new features and started to get a lot of bugs. This is why browser used to have way more bugs. Nowadays there are multiple big browsers and there is a more universal support of features.

<br/>  

# Chapter 14: The Document Object Model

### Document structure
`DOM` (Document Object Model) is the structure browsers use to represent a HTML file. For each box, there is an object, which we can interact with to find out things such as what HTML tag it represents and which boxes and text it contains.

### Trees
A tree is a structure that starts with one point, the root. From the root it expands into subelements/child elements. Eventually the tree branches will reach the leaves. The leaves are for example pieces of text or comment nodes.

### Moving through the tree
In theory you could move anywhere inside the DOM using parent and child links. But JS gives multiple convenience links:
- `firstChild`
- `lastChild`
- `previousSibling`
- `nextSibling`

### Finding elements
If you want to find a specific node in the DOM by following a fixed path starting with document.body is a bad idea. The structure of the DOM can change, and whitespaces between children of a parent are also seen as a child by JS. It is better to use one of the following:
- `document.body.getElementsByTagName("a")[0];`
- `getElementsByClassName`
- `getElementById`

### Changing the document
You can change almost everything in the DOM using JS. These are multiple methods you can use:
- `remove`: remove them from their current parent node
- `appendChild`: adds new child to the end of the list of children of that node
- `insertBefore`: inserts the node given as the first argument before the node given as the second argument
- `replaceChild`: replaces a child node with another node. As arguments it needs an existing node and a new node. The replaced node must be a child of the element the method is called on.

### Creating nodes
Text nodes are created with the `document.createTextNode` method. If you loop child elements by using `getElementsByTagName` method you need to loop from end to beginning (i--). I don't exacly understand how it works, but just look into it when using it. 
To create element nodes, you can use the `document.createElement` method. This method takes a tag name and returns a new empty node of the given type.

### Layout
The size and position of an element can be accessed from JavaScript:
- `offsetWidth`:
- `offsetHeight`: 
- `clientWidth`:
- `clientHeight`: 
- `getBoundingClientRect`: (pageXOffset)

<br/>  

# Tag Name exercise
Wtf

<br/>  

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



