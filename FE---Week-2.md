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

# Chapter 14: The Document Object Model

### Document structure
`DOM` (Document Object Model) is the structure browsers use to represent a HTML file. For each box, there is an object, which we can interact with to find out things such as what HTML tag it represents and which boxes and text it contains.

### Trees


