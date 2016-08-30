# Index
1.  [Using flatm8's `app` object](#using-flatm8s-app-object)
2.  [`app.elements`: Object](#appelements-object)
3.  [`app.listeners`: Object](#applisteners-object)
4.  [`app.events`: Object](#appevents-object)
5.  [`app.connectors`: Object](#appconnectors-object)
6.  [`app.templates`: Object](#apptemplates-object)
7.  [`app.helpers`: Object](#apphelpers-object)
8.  [`app.startup`: Array](#appstartup-array)
9.  [`app.data`: Object [Note: Under consideration]](#appdata-object-note-under-consideration)
10. [Page script wrapper](#page-script-wrapper)
11. [The complete example](#the-complete-example)

# Using flatm8's `app` object
Flatm8 groups all functionality below a single variable: `app`. In debug mode, it is attached to the `window` object. It is structured like so: 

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
app.events.startSearch = function(event) {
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
*startup* consists of callbacks to call once the app has finished loading. This makes adding additional, page-specific scripts pretty simple: You can just push a function containing your scripts code to `app.startup`.

**Example:** Add the search functionality to the app on startup

````javascript
app.startup.push(function() {
  app.listeners.addSearchEvents();
});
````

## `app.config`: Object
the *config* object is a read-only property (to prevent lazy developers from using it as a convenient way around clean programming) that holds the app configuration data received from the server. It is fetched asynchronously using socket.io and available for use as soon as the app has finished loading.

## `app.data`: Object [Note: Under consideration]
*data* was meant to be a simple exchange storage for data that needs a temporary storage location but feels kind of like bad style to me. It is not used currently, so it will maybe be removed in the near future.

# Page script wrapper
All pages have their own, dedicated script. That will change if the application is transform into a single state app with async content fetching, but currently, every page is a single GET request.  
The script needs to be structured like so:  

````javascript
var app = require('./app'); // load the framework dependency
require('./main')(app);     // register the shared functionality

// wrap the whole code in an IIFE and inject the app
(function(app) {

  // code goes here
})(app);
````

# The complete example
The sections above described a simple functionality addition: A search form that sends a term to the server and renders the results it gets back. Plugging it all together, the example looks like this:

**search-page.js**

````javascript
var app = require('./app');
require('./main')(app);

(function(app) {
  app.startup.push(function() {
    /**
     * register the elements used
     */
    app.elements.searchTermInput = document.getElementsByClassName('search-term')[ 0 ];
    app.elements.startSearchButton = document.getElementsByClassName('start-search')[ 0 ];
    app.elements.searchResultList = document.getElementsByClassName('search-results')[ 0 ];

    /**
     * attach the event listeners
     */
    app.listeners.addSearchEvents = function() {
      app.on('click', app.elements.startSearchButton, app.events.startSearch);
    }

    /**
     * handle the event
     */
    app.events.startSearch = function(event) {
      event.target.classList.add('loading');

      var term = app.elements.searchTermInput.value;

      app.connectors.getSearchResults(term, function() {
        event.target.classList.remove('loading');
      });
    }

    /**
     * retrieve search results from the server
     */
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

    /**
     * create a search result template
     */
    app.templates.searchResult = function(result) {
      return app.helpers.createElement(
        '<a href="' + result.link + '"><article class="search-result">' +
        '<h2>' + result.title + '</h2>' +
        '<p>' + result.snippet + '</p>'
        '</article></a>'
      );
    }

    /**
     * run the listener function
     */
    app.listeners.addSearchEvents();
  });
})(app);
````