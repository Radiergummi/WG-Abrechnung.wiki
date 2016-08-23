# Using flatm8's `app` object
Flatm8 exposes one global variable: `app`. It is structured like so: 

## `app.elements`
The *elements* realm groups all identified elements on the page for easier access in events and methods. 

**Example:**  

````javascript
app.elements.startSearchButton = document.getElementsByClassName('start-search')[ 0 ];
````

## `app.listeners`
The *listeners* realm groups all methods that attach event listeners to 

## `app.events`


## `app.connectors`


## `app.helpers`


## `app.templates`


## `app.startup`


## `app.config`


## `app.data`

