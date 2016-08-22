# Using flatm8's `app` object
Flatm8 exposes one global variable: `app`. It is structured like so: 

    app = {
      listeners: {},
      events: {},
      connectors: {},
      elements: {},
      helpers: {},
      templates: {},
      startup: [],
      config: {},
      data: {}
    };