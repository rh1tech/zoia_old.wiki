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

* Then, let's create API for your new module. API should contain all functions available from `/api/example/` URL. Paste the following code as an example:

```javascript
const path = require('path');
// Load helper fundctions from Module.js
const Module = require(path.join(__dirname, '..', '..', 'core', 'module.js'));
// Load validation module (core)
const validation = new(require(path.join(__dirname, '..', '..', 'core', 'validation.js')))();
// Use co-router instead of router to support async functions
const Router = require('co-router');
// Load configuration file when required
// const config = require(path.join(__dirname, '..', '..', 'etc', 'config.js'));
// Load example validation scheme
const exampleFields = require(path.join(__dirname, 'schemas', 'exampleFields.js'));

module.exports = function(app) {
    // Load logging module (https://www.npmjs.com/package/loglevel)
    const log = app.get('log');
    // Load database instance
    const db = app.get('db');
    // This is /api/example/email route
    const email = async(req, res) => {
        // We will return JSON here
        res.contentType('application/json');
        // If not authorized as admin (status=2), reject
        if (!Module.isAuthorizedAdmin(req)) {
            return res.send(JSON.stringify({
                status: 0
            }));
        }
        // Load validation scheme
        const fieldList = exampleFields.getExampleFields();
        // Check if request match our validation scheme
        let fields = validation.checkRequest(req, fieldList);
        // Get list of non-validated (failed) fields
        let fieldsFailed = validation.getCheckRequestFailedFields(fields);
        // If there are any failed fields, return
        if (fieldsFailed.length > 0) {
            return res.send(JSON.stringify({
                status: 0,
                fields: fieldsFailed
            }));
        }
        try {
            // Get data from database (username = requested username)
            const items = await db.collection('users').find({ username: fields.username.value }).toArray();
            // If there're no items, let's return an error
            if (!items || !items.length) {
                throw new Error('No e-mail address found');
            }
            // Make data hash...
            let data = {
                status: 1,
                email: items[0].email
            };
            // ...and return it back
            res.send(JSON.stringify(data));
        } catch (e) {
            // Log the error occured
            log.error(e);
            // Send the error back to user
            res.send(JSON.stringify({
                status: 0,
                error: e.message
            }));
        }
    };
    // Create Router instance
    let router = Router();
    // Define routes (use either get or post here)
    router.get('/email', email);
    // Return routes
    return {
        routes: router
    };
};
```

* The next step is to create paste the following code to the `module.js` file within your `./modules/example` folder:

```javascript
module.exports = function(app) {
    const path = require('path');
    // Load the API
    const api = require(path.join(__dirname, 'api.js'))(app);
    // Return the data
    return {
        // We've got some API
        api: {
            // Prefix to use, currently: /api/example
            prefix: '/example',
            // Export the API routes
            routes: api.routes
        }
    };
};
```

* You are ready to test! Let's start up the Zoia and check the following URL (let's assume you're not authorized yet):

`http://127.0.0.1:3000/api/example/email?username=admin`

* The response should be as following (which means "no success"):

`{status:0}`

* Now, let's authorize as an admin and open up the same URL once again. You shall get the following JSON as response:

`{"status":1,"email":"info@example.com"}`

* You may also create another routes which won't require authorization or won't require Administrator to function. Let's assume that any authorized user may get his own status from database. Paste the following code after the `email` function in `api.js` file:

```javascript
    // This is /api/example/mystatus route
    const mystatus = async(req, res) => {
        // We will return JSON here
        res.contentType('application/json');
        // If not authorized (status<1), reject
        if (!Module.isAuthorized(req)) {
            return res.send(JSON.stringify({
                status: 0
            }));
        }
        try {
            // Get data from database (username = current username authorized)
            const items = await db.collection('users').find({ username: req.session.auth.username }).toArray();
            // If there're no items, let's return an error
            if (!items || !items.length) {
                throw new Error('No e-mail address found');
            }
            // Make data hash...
            let data = {
                status: 1,
                userStatus: items[0].status
            };
            // ...and return it back
            res.send(JSON.stringify(data));
        } catch (e) {
            // Log the error occured
            log.error(e);
            // Send the error back to user
            res.send(JSON.stringify({
                status: 0,
                error: e.message
            }));
        }
    };
```

* Create the new route for `mystatus` function:

```javascript
router.get('/mystatus', mystatus);
```

* Restart Zoia and open up the following URL:

`http://127.0.0.1:3000/api/example/mystatus`

* You should get the following response (logged as `admin` user for example):

`{"status":1,"userStatus":2}`

* Let's start building our backend moduile. First, create the language file (en.json) in your `./modules/example/lang` directory:

```javascript
{
	"title": "Example module",
	"Up and running.": "Up and running."
}
```

* Now, let's create a simple backend script for your Administration panel. Paste the following code to the `backend.js` file:

```javascript
```