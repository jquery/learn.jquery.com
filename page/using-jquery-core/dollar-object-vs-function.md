<script>{
	"title": "$ vs $()",
	"level": "beginner",
	"source": "http://jqfundamentals.com/legacy",
	"attribution": [ "jQuery Fundamentals" ]
}</script>

Until now, we've been dealing entirely with methods that are called on a jQuery object. For example:

```
$( "h1" ).remove();
```

Most jQuery methods are called on jQuery objects as shown above; these methods are said to be part of the `$.fn` namespace, or the "jQuery prototype," and are best thought of as jQuery object methods.

However, there are several methods that do not act on a selection; these methods are said to be part of the jQuery namespace, and are best thought of as core jQuery methods.

Consider two methods that share a name. In this guide, [`.each()`](https://api.jquery.com/each/) means the method defined on `$.fn`. Call it on a selection to visit each matched element:

```
$( "h1" ).each(function( index, heading ) {
    console.log( heading.textContent );
});
```

[`$.each()`](https://api.jquery.com/jQuery.each/) is a [utility method](/using-jquery-core/utility-methods/) defined on `$` itself. Pass the array or object you want to visit as its first argument:

```
$.each( [ "Introduction", "Examples" ], function( index, title ) {
    console.log( title );
});
```

Both callbacks receive an index and a value in these examples. The first visits headings in the selection. The second visits strings in the array.
