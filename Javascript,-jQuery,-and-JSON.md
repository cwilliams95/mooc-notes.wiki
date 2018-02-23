### Course by The University of Michigan

# Table of Contents
  1. [Week 1](#week-1)
  2. [Week 2](#week-2)

# Week 1
## Course Introduction
- This is a MVC(Model-View-Controller) based course
- Focus is on browser-based JS, not server-side (Node.js)

## JS Overview
- Invented by Brandon Eich on NetScape in 1995. Named after Java, based on C.

- In PHP, code is run on a server and outputs to the browser

- JS is compiled with the DOM

- The 'document' in JS is a predefined obj that gives access to the DOM

## Error Handling / Debugging
- *alert()* **pauses execution** until you press ok on the dialog, unlike *console.log*

- *return false;* suppresses the default behavior when inline with HTML (in an onclick for an a tag, it would not follow the link)

- A single error in a file/script tag will kill that entire block of code, but not separate blocks that follow

- **THERE IS A GODDAMN BUTTON IN THE CONSOLE TO PRETTIFY JS**

## JS Core Language Features
- **Style:** Use single quotes for str constants (to differentiate from HTML double quotes)

- *==* is numerical equality (*false == 0*)
  *===* is 'identical to' (*false !=== 0*)

 - *isNaN()* to check for NaNs

 - By default functions have GLOBAL scope. So include a declaration (var or const) to declare as local.

 - Array constructor: *var arr = Array(1,2);* and [] is shorthand

 - looping: *for (val in vals)* where *val* would be the key for key-value pairs and *vals[val]* would be the value

 ## DOM
 - *console.dir()* gives the expandable subtree of the selector

 ## Syntax Tidbits
 - Checking if a str contains a char: *str.indexOf('c') == -1*

# Fin
### This is an introductory course that focuses heavily on PHP, which I am not interested in. I am abandoning this course, but will leave these notes up.
