From _[wikipedia](https://en.wikipedia.org/wiki/Bookmarklet)_

A bookmarklet is a [bookmark](https://en.wikipedia.org/wiki/Internet_bookmark) stored in a [Web Browser](https://en.wikipedia.org/wiki/Web_browser) that contains [JavaScript](https://en.wikipedia.org/wiki/JavaScript) commands that add new features to the browser. 

Bookmarklets are [Unobtrusive Javascript](https://en.wikipedia.org/wiki/Unobtrusive_JavaScript) stored as the [URL](https://en.wikipedia.org/wiki/Uniform_Resource_Locator) of a bookmark in a web browser or as a [Hyperlink](https://en.wikipedia.org/wiki/Hyperlink) on a [Web Page.](https://en.wikipedia.org/wiki/Web_page)

```javascript

/* anonymous function */

(function(global, modules){

 /* setup */

 modules['export'] = function(){
  return {

  }
 };

 /* new instance, closure, delete modules */

 if(typeof global !== 'undefined'){

 }

})(this, {});/*objects within the anonymous functions scope*/
```
