Used to render HTML templates using Nunjucks template engine.

## Constructor

`constructor(dir, app)`
* dir: directory where template files are located at (normally it's `path.join(__dirname, 'views')`)
* app: express.js instance

## Methods

`setFilters(filters)`

Set Nunjucks async filters to use in HTML rendering

* filters: a hash of filters, example: { filter1: function(){}, filter2: function(){} } 