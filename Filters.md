To render your templates, Zoia uses the [Nunjucks](https://mozilla.github.io/nunjucks/) template engine. It is very powerful and has a lot of features like if-else syntax, 'for' cycle etc.
One of the most useful features are filters. They do practically allow you to execute Javascript functions within your templates. This is really awesome in case you need no make a database query or any other async query within your template.
There are two kinds of filters available: callback functions (that's what Nunjucks is supporting) and async functions (which can be used to render some content directly from Pages module).
Let's suppose you've already [created an example module](https://github.com/xtremespb/zoia/wiki/Create-your-own-module-(tutorial)) and can simply modify the source code to include your filters.
* Edit the `frontend` module and paste the following code there:

```javascript

```