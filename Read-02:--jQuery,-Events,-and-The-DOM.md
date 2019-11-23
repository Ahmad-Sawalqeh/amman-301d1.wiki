# JQuery

jQuery is a javascript file that you include in your web page. It lets you find elements using CSS-style selectors and then do something with the elements using jQuery methods.

1. SELECT ELEMENTS:
`$('li.hot')` JQuery Object.
2. PERFORM TASKS:
`$('li.hot').addClass('complete');` method
3. HANDLE EVENTS:

jQuery's motto is "Write less, do more," because it allows you to achieve the same goals but in fewer lines of code than you would need to write with plain JavaScript.

## DOING THINGS WITH YOUR SELECTION:

* Content filters:
`.html()`, `text()`, `replaceWith()`, `remove()`.<br>
`before()`, `after()`, `append()`, `empty`, `add()`.<br>
`attr()`, `removeAttr()`, `removeClass()`, `css()`, `addClass()`.<br>
`val()`, `isNumeric()`.<br>

* Finding/Inserting elements:
`find()`, `parent()`, `children()`, `siblings()`, `next()`, `prev()`.<br>
`eq()`, `lt()`, `gt()`.<br>

* Dimension/Position:
`height()`, `width()`, `innerHeight()`, `innerWidth()`, `outerHeight()`, `outerWidth()`.<br>

* Effects & Animation:
`show()`, `hide()`, `toggle()`, `fadeIn()`, `fadeOut()`, `fadeToggle()`, `animate()`.<br>

* Events:
`ready()`, `load()`, `on()`.<br>

## Checking a page is ready to work with:
jQuery's .ready() method that the page is ready for your code to work with.
```
$(document).ready(function(){
// Your script goes here
});

//  OR

$(function(){
// Your script goes here
});
```














