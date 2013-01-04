## Calling with jQuery

```js
$('#frame').sly( [ options [, callbackMap ] ] );
```

### [ options ]

Object with sly options. All options are detailed in the [Options Wiki page](https://github.com/Darsain/sly/wiki/Options).

### [ callbackMap ]

Object with functions that should be bound to callbacks before anything happens. Example:

```js
$('#frame').sly(options, {
	load: function (position, $items, relatives) {},
	move: [
		function (position, $items, relatives) {},
		function (position, $items, relatives) {}
	]
});
```

This example will bind one function to `load` event, and two functions to `move` event.

To see all available events and arguments they receive, head over to [Callbacks & DOM Events documentation](https://github.com/Darsain/sly/wiki/Callbacks-&-DOM-Events).

## Calling directly Sly class

When you want a complete control over Sly, and have direct access to all methods, you can create and save a new Sly instance yourself.

```js
var sly = new Sly(frame, options, callbackMap);
```

New instance has to be than initiated. That is to give you time to bind callbacks before anything happens.

```js
sly.init();
```

The `.init()` method returns the very same instance it is called on, so if you are binding callbacks via a `callbackMap` argument, or not binding callbacks at all, you can initiate the instance right after the `new Sly` call. the `sly` variable will be the same.

```js
var sly = new Sly(frame, options, callbackMap).init();
```

Now you can use all methods directly on this instance.

```js
sly.activate(1); // Activates 2nd element
sly.reload();    // Reload Sly
```

### frame

Argument can be a raw or a jQuery wrapped DOM element. Examples:

```js
var sly = new Sly(document.getElementById('frame')); // DOM element
var sly = new Sly(jQuery('#frame'));                 // jQuery object
```

## API documentation

- [Markup](https://github.com/Darsain/sly/wiki/Markup) - how should the HTML look like
- [Options](https://github.com/Darsain/sly/wiki/Options)
- [Methods](https://github.com/Darsain/sly/wiki/Methods)
- [Callbacks & DOM Events](https://github.com/Darsain/sly/wiki/Callbacks-&-DOM-Events)