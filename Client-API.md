# Using flatm8's `app` object
Flatm8 exposes one global variable: `app`. It is structured like so: 

## `app.elements`: Object
The *elements* realm groups all identified elements on the page for easier access in events and methods. 

**Example:** Create a reference to the button with class `start-search`.  

````javascript
app.elements.startSearchButton = document.getElementsByClassName('start-search')[ 0 ];
````

## `app.listeners`: Object
The *listeners* realm groups all methods that attach event listeners to identified elements in `app.elements`.

**Example:** Add the `startSearch` event on click to the start search button.  

````javascript
app.listeners.addSearchEvents = function() {
  app.on('click', app.elements.startSearchButton, app.events.startSearch);
}
````

## `app.events`: Object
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

## `app.connectors`: Object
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

## `app.templates`: Object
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

## `app.helpers`: Object
The *helpers* realm groups all helper methods. Even though some important helpers are direct properties of `app`, helper methods should generally be bound to the *helpers* realm to avoid app namespace pollution.

**Example:** Register the `createElement` helper to convert strings into `HTMLElement`s.

````javascript
app.helpers.createElement = function(elementString) {
  return (new DOMParser()).parseFromString(elementString, 'text/html').body.childNodes[ 0 ];
};
````

## `app.startup`: Array
*startup* consists of callbacks to call once the app has finished loading. This makes adding additional, page-specific scripts pretty simple

## `app.config`


## `app.data`

