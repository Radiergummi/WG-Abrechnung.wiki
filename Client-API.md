# Using flatm8's `app` object
Flatm8 exposes one global variable: `app`. It is structured like so: 

## `app.elements`
The *elements* realm groups all identified elements on the page for easier access in events and methods. 

**Example:** Create a reference to the button with class `start-search`.  

````javascript
app.elements.startSearchButton = document.getElementsByClassName('start-search')[ 0 ];
````

## `app.listeners`
The *listeners* realm groups all methods that attach event listeners to identified elements in `app.elements`.

**Example:** Add the `startSearch` event on click to the start search button.  

````javascript
app.listeners.addSearchEvents = function() {
  app.on('click', app.elements.startSearchButton, app.events.startSearch);
}
````

## `app.events`
The *events* realm groups all event callbacks to be used in listeners.

**Example:** Add the `startSearch` event on click to the start search button.  

````javascript
app.listeners.startSearch = function(event) {
  event.target.classList.add('loading');

  var term = app.elements.searchTermInput.value;

  app.connectors.getSearchResults(term, function() {
    event.target.classList.remove('loading');
  });
}
````

## `app.connectors`
The *connectors* realm groups all methods that use `socket.io` to fetch data from the server.

**Example:** Fetch search results from the server and append them to the list, if any.  

````javascript
app.connectors.getSearchResults = function(term, callback) {
  app.io.emit('search.getResults', term, function(error, results) {
    if (error) {
      console.error(error);
      return callback();
    }

    if (! results) {
      app.elements.searchResultList.appendChild(
        app.templates.noSearchResults()
      );
    }

    for (var result = 0; result < results.length; result++) {
      app.elements.searchResultList.appendChild(
        app.templates.searchResult(results[ result ])
      );
    }

    return callback();
  });
}
````

## `app.templates`
The *templates* realm groups all methods that return HTMLElements.

**Example:** Create an element link from string.  

````javascript
app.templates.searchResult = function(result) {
  return app.helpers.createElement(
    '<a href="' + result.link + '"><article class="search-result">' +
    '<h2>' + result.title + '</h2>' +
    '<p>' + result.snippet + '</p>'
    '</article></a>'
  );
}
````

## `app.helpers`
The *helpers* realm groups all helper methods.

**Example:**

## `app.startup`


## `app.config`


## `app.data`

