A scratchpad of notes for ideas on a roadmap for learning Javascript.

I might have strayed into other areas of web dev here. Maybe I've gone off-topic too far? [Tim.]

You won't go far wrong with the FreeCodeCamp Front end, Visualization and Back end certs.

Basic Tooling and workspace set up: this was not explained well anywhere when I started learning. No-one even explained that an editor can be set to auto-save, or how to auto-reload a browser.

## Windows/Mac/Linux

It is far easier to get set up, install applications etc with Linux/Mac OS.

## Editor wars

Get a code editor with syntax highlighting, and ideally code snippets/completion. Good options are Emacs? Atom, Sublime(nag screens), Microsoft Visual Code. Update: just tried Visual Code... the best editor I've used. Almost everything is there out of the box. I suggest trying this one first if you can stomach the fact that it's from M$! ;-)

Code editor should be able to save automatically, without having to CTRL+S all the time.

Everyone has favourites, try a few.

ESLint, a code linter plugin, works inside of your code editor. Will advise of inconsistencies and bad form in your code. Really useful to point out mistakes.

## HTML

How to view changes and get the page to auto-reload. Atom has a package for this. There are browser reload extensions also. Once you get to frameworks/npm they also have more advanced server and browser reloaders included (e.g. Webpack's webpack-dev-server).

## CSS

Responsive Design

More advanced CSS users use SASS

Bootstrap
Flexbox

## Core Javascript

Recognising the differences between OOP and Functional styles when you see them

Recognising function declarations vs function statements

Learn for loops, then don't spend too much time before replacing for loops where possible with array.map, array.reduce, array.filter, array.filter, array.some, array.splice, array.slice etc.

How to use Chrome Dev-Tools to debug and figure out what's happening in your code. also good for HTML and CSS errors and making changes.

CodeWars is a good site for learning algorithms and how to think like a programmer.

## ES6 vs ES5

Recognise the different syntax so don't get thrown off.

Babel can be used to allow you to write ES6 and 'transpile' down to a lower version of Javascript for the production deployment, so good to learn ES6 even though not fully supported by browsers yet.

## Front-End frameworks

Most popular? are React (just the front end View framework, does not include a model or controller) and Angular 1 and 2 (full frameworks, distinct from one another)

## Node.js

Javascript on the back end, the server (rather than front end in the browser)

Also required for NPM.

## Express.js

Goes alongside Node.js as a backend web application server framework for building web applications and API's.

## NPM

Node Package Manager

Installs modules and dependencies for your apps.

e.g. Nodemon for restarting dev server after each change
Express, a back end framework
Babel, converting versions of Javascript

## Webpack or other task runner apps (Grunt & Gulp on the decline)

run various tasks on the code prior to viewing the output or putting into production, e.g. converting code from one version of the language to another, compiling SASS to CSS, compacting multiple files into one, minifying code.

## Beginner Ah-Ha! moments

- That there is always an output (return value) of a statement/function and this is what is used when chaining one output to be the input of the next function.
- Understanding strings vs arrays and objects, and that there are a core handful of different methods for each type that you will use over and over again. Learn these handful for each type, what parameters they have, what they expect in, what they do to the things passed in, and what they output. Learn whether the method mutates the input, or returns a new object.
- To think of functions in terms of an input, and some output. Does the function work entirely with what's passed in as an argument/s (, and spit out something new, like an object or primitive value, does it use something from elsewhere, for example grabbing a global variable, and does it make a change to some other thing in its outside world, or does it use a combination of these inputs/outputs. Relationships here to pure functions and mutating values: pros and cons. Don't know why I didn't pick up on this for sooo long.
- Two types: primitives and objects. The difference between passing a value (primitives) and passing a reference (objects), and the effect that has when functions make changes to these types.
- jQuery or its JS vanilla equivalent is how you get your JS to actually make changes to the page (at least initially, until you learn a framework like React/Angular)
- W3Schools is not as evil as the pros will have you believe. MDN might be the one-true-source but is not as easy to understand much of the time. Use both.
- Synchronous and Asynchronous Javascript. How to spot the difference and recognise when your code might not be working because of Asynchronous nature. 
- Callbacks, related to Async. Recognising and understanding the basics of what they're doing.
- Functions can only output one thing. If you need to output several values you have to wrap them up in a single  object, for example an array of values, or an object with key:value pairs to pass back out. The function on the outside that receives this object will need to extract the values to variables to continue to use them.

## Version control

Git

## Testing

Mocha

## Uploading to a server: Deployment

FTP
SSH
Flightplan

## Databases

Use LocalStorage for a stepping stone between the basics and full databases. Stores data persistently (or per session) in the browser in a format like a javascript object. You 'stringify' the object before storing in LocalStorage, as LocalStorage can only store strings, and de-stringify or parse back to an object when you read from LocalStorage to convert back into an object.

MongoDB is a 'document' type database; it uses JSON style data objects, so will feel familiar to working with javascript objects. Taught by FreeCodeCamp.

SQL type databases, like PostgreSQL. The traditional style of database with tables and SQL.