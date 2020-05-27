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




# Chapter 18: HTTP and Forms