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

# Chapter 15: Handling Events
### Event Handlers
A good way to notify your program that an event such as a keypress is being used is a `addEventListener`. This method registers input as soon as it is used, and links it to a function within your code.

### Event and DOM Nodes
You can also use `removeAddEventListener` to remove `addEventListener`.

### Propagation
When you click a button that has a eventListener, located inside a p that also has a eventListener. The program will register a click on both nodes. The more specific node event will go first, and the parents will go after it. This is called `Propagation`. You can stop this by using the method `stopPropagation`. 
  
If you have multiple eventListeners inside a parent node, the `target` property to handle events. You can use this property to ensure that you’re not accidentally handling something that propagated up from a node you do not want to handle.

### Default Actions
Browsers and OS have default behaviors. JS events mostly happen before the default behaviors of systems. If this doesn't happen and you want to change the default behavior you can use `preventDefault`. You need to have a really good reason to change this behavior, because it can be annoying and confusing for users.

### Key Events
You need to be careful when using the `keydown` event (there is also a `keyup` event). This does not only activate once you press it, but it keeps repeating when you hold it down. You also need to watch if the user is not pressing an other button at the same time. keydown a is not keydown A. You can watch these by using `shiftKey`, `ctrlKey`, `altKey`, and `metaKey`.

### Mouseclicks
`mousedown` and `mouseup` are similar to keydown and keyup with buttons. You can also use the `click` and `dblclick` event.

To get precise information about the place where a mouse event happened, you can look at its `clientX` and `clientY` properties, which contain the event’s coordinates (in pixels) relative to the top-left corner of the window. Or use the `pageX` and `pageY` which are relative to the top-left corner of the entire document. 

### Mousemotion
Every time you move your mouse a `mousemove` event is fired. This is a useful method for for instance a drag and drop menu. 

### Touch Events
Touching the screen doesn't workt the same as moving a mouse. The `click` event on buttons does work, but `mousemove` doesn't. When a finger starts touching the screen, you get a `touchstart` event. When it is moved while touching, `touchmove` events fire. Finally, when it stops touching the screen, you’ll see a `touchend` event. You’ll often want to call `preventDefault` in touch event handlers to override the browser’s default behavior.

### Scroll Events
Whenever an element is scrolled, a `scroll` event is fired.

### Focus Events
When a module gains a focus, a `focus` method is fired. When it loses focus a `blur` event is fired.

### Load event
When a page is done loading a `load` event fires. When a page is closed or navigated away from (for example, by following a link), a `beforeunload` event fires. The main use of this event is to prevent the user from accidentally losing work by closing a document. 

### Events and the event loopvents and the event loop