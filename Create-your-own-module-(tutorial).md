To create your own module for Zoia, please follow the steps below.

* Create your module directory within `./modules` folder, e.g. `./modules/example`
* In the following example we will create both API, frontend and backend modules, and filters. Therefore, you will need to create the following file structure within your `example` folder: module.js, api.js, backend.js, frontend.js, install.js.
* You will also need the following folders within your `example` directory: lang (will contain language files), schemas (will contain validation schemas), static (will contain static files), views (will contain template views).
* First, let's create the validation scheme for our module (you may create as many as you need). Create a file called `exampleFields.js` in `schemas` directory and paste the following code here:

```javascript
((function(vars, global) {
    for (let i in vars) {
        global[i] = vars[i];
    }
})({
    // Function to return hash of fields
    getExampleFields: function() {
        return {
            // Field name, should match the one from request
            username: {
                // Is the field mandatory?
                mandatoryCreate: true,
                // Min and max field length
                length: {
                    min: 3,
                    max: 20
                },
                // Field type (will check against typeof)
                type: 'string',
                // RegExp for field
                regexp: /^[A-Za-z0-9_\-]+$/,
                // Function to process the value after the validation
                process: function(item) {
                    return item.trim().toLowerCase();
                }
            }
        };
    }
}, typeof exports === 'undefined' ? this : exports));
```

* Then, let's create API for your new module. API should contain all functions available from `/api/example/` URL. Paste the following code as an example
