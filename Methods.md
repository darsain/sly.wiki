Sly has a bunch of very useful methods that provide almost any functionality required. You can call them via a `.sly()` proxy, or directly on a Sly object. You can get the object by:

```js
// Retrieving it from a FRAME element data
var sly = $('#frame').sly(options).data('sly');

// Creating a Sly instance manually, and storing it in a variable
var sly = new Sly($('#frame'), options).init(); // Has to be initiated
```

You can than call all methods directly on a Sly object.

```js
sly.activate(2);
```

The same method called via a `.sly()` proxy than looks like this:

```js
$('#frame').sly('activate', 2);
```

## Methods

#### init

```js
sly.init();
```

Initiates Sly instance. Needed only when ignoring jQuery, and calling `Sly` class directly as documented in the [Introduction](https://github.com/Darsain/sly/wiki).

This method returns the very same object it was called on, so you can chain it right after the instance creation:

```js
var sly = new Sly(frame, options, callbackMap).init();
```

The purpose if this method is to give you space to register callbacks to Sly events before anything happens.

---

#### getPos

```js
sly.getPos( [item] );
```

Returns a position object of a requested item, or a SLIDEE position object.

- **item:** Index, DOM element, or a selector, based on a current navigation type.

When `item` argument is omitted, it will return the current SLIDEE position object, which looks like this:

```
{
	cur: 100,  // current position
	dest: 300, // when in animation, this is the destination
	min: 0,    // min position - i.e. start
	max: 2000  // max position - i.e. end
}
```

In non-item based navigation, you can pass a selector, DOM element, or a jQuery object with element present somewhere in SLIDEE.

In item based navigation, item has to be a direct child of SLIDEE, and you can also pass just it's index, starting at **0** for a first item.

The returned object of an item position looks like this:

```
{
	start: 300, // item position from start of the frame
	center: 0,  // item position in the center of the frame
	end: 2000,  // item position in the end of the frame
	size: 38    // size of an item in the correspondent sly direction
}
```

---

#### getRel

```js
sly.getRel();
```

Returns a relatives object. Some of the properties are relevant only in item-based navigation:

```
{
	activeItem: 3,    // current active item index
	activePage: 0,    // current active page index
	firstItem: 0,     // first completely visible item in a FRAME
	centerItem: 2,    // item lying in the center of a visible FRAME
	lastItem: 4,      // last completely visible item in a FRAME
	frameSize: 940,   // FRAME size in a direction of a current sly
	sbSize: 940,      // scrollbar size in a direction of a current sly
	handleSize: 157,  // scrollbar handle size in a direction of a current sly
	items: 30,        // number of items
	pages: 6,         // number of pages
	slideeSize: 5640  // SLIDEE size in a direction of a current sly
}
```

---

#### activate

```js
sly.activate( item );
```

Activates an item, and depending on a navigation type, repositions it. Irrelevant in non-item based navigation.

- **item:** Index or DOM element of an item in SLIDEE that should be activated. Items index starts at 0.

---

#### activatePage

```js
sly.activatePage( index );
```

Activate a page.

- **index:** Index of a page that should be activated, starting at 0.

---

#### cycle

```js
sly.cycle();
```

Start automated cycling.

---

#### pause

```js
sly.pause();
```

Pause automated cycling.

---

#### toggle

```js
sly.toggle();
```

Start when paused, or pause when cycling.

---

#### destroy

```js
sly.destroy();
```

Removes `sly` instance, resets positions, and unbinds all attached events. When called via `.sly()` proxy, you can also use an alias:

```js
$('#frame').sly(false); // does the same thing
```

---

#### next

```js
sly.next();
```

Activates next item. Irrelevant in non-item based navigation.

---

#### prev

```js
sly.prev();
```

Activates previous item. Irrelevant in non-item based navigation.

---

#### nextPage

```js
sly.nextPage();
```

Activates next page. When **forceCentered** navigation is used, this is a mere alias of `.next()` method.

---

#### prevPage

```js
sly.prevPage();
```

Activates previous page. When **forceCentered** navigation is used, this is a mere alias of `.prev()` method.

---

#### on

```js
sly.on(eventName, callback);
```

Registers a callback to one of the Sly events. All available events and arguments they receive can be found in the [Events documentation](https://github.com/Darsain/sly/wiki/Events).

- **eventName:** `Mixed` Name of the event, or callback map object.
- **callback:** `Mixed` Callback function, or an array with callback function.

Passing the callback map object as a first argument:

```js
sly.on({
	load: function () {},
	move: [function () {}, function () {}]
});
```

Binds one callback to `load` event, and two callbacks to `move` event.

---

#### off

```js
sly.off(eventName [, callback ]);
```

Removes one, multiple, or all callbacks from one of the Sly events.

- **eventName:** `String` Name of the event.
- **callback:** `Mixed` Callback function, or an array with callback functions to be removed. Omit to remove all callbacks.

---

#### reload

```js
sly.reload();
```

Reloads `sly` instance. Call it if any change has happened to SLIDEE content, like things have been appended, removed, or resized.

---

#### set

```js
sly.set( [ propertyName/object [, value ] ] );
```

Updates one, or multiple values in an options object.

```js
sly.set('speed', 0); // Updates one property in options object
sly.set({ speed: 0, cycleInterval: 0 }); // Extends current options object
```

Right now only a simple options can be updated (like `speed`, `cycleInterval`, class names ...).

---

#### slideTo

```js
sly.slideTo( position );
```

Animate SLIDEE to a specific position. In item based navigation, final position will be adjusted to snap items to edge/center of the frame.

- **position:** `Integer` New SLIDEE position. It will be adjusted to fit within `pos.min` and `pos.max`.

---

#### slideBy

```js
sly.slideBy( delta );
```

Animate SLIDEE by an amount of pixels. In item based navigation, final position will be adjusted to snap items to edge/center of the frame.

- **delta:** `Integer` New SLIDEE position. Negative animates towards the beginning, positive towards the end. The final position will be adjusted to fit within `pos.min` and `pos.max`.

---

#### toCenter

```js
sly.toCenter( [ target ] );
```

Positions **target** to the center of a visible FRAME. When no **target** is passed, the whole SLIDEE will be used.

**target:** In item based navigation, it can be an item index, or an item DOM element. When no **itemNav** is enabled, it can be a selector or a DOM element of anything inside of SLIDEE.

Examples:

```js
// Item based navigation
sly.toCenter(2); // Position 3rd item in SLIDEE to the center
sly.toCenter($items.eq(1)); // Position 2nd item in SLIDEE to the center

// Non item based content
sly.toCenter('h2'); // Position first H2 element in SLIDEEto the center
var $2ndHeader = $('h2').eq(1);
sly.toCenter($2ndHeader); // Position second H2 element in SLIDEE to the center
```

---

#### toStart

```js
sly.toStart( [ target ] );
```

Animates target to the start of a visible frame. Doesn't work for items when any type of centered item navigation is used, but you can still use it to go to the start of the SLIDEE.

**target:** In item based navigation, it can be an item index, or an item DOM element. When no **itemNav** is enabled, it can be a selector or a DOM element of anything inside of SLIDEE.

---

#### toEnd

```js
sly.toEnd( [ target ] );
```

Animates target to the end of a visible frame. Doesn't work for items when any type of centered item navigation is used, but you can still use it to go to the start of the SLIDEE.

- **target:** In item based navigation, it can be an item index, or an item DOM element. When no **itemNav** is enabled, it can be a selector or a DOM element of anything inside of SLIDEE.