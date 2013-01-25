There is an event being triggered for almost any action sly does. You can manage callbacks for these events with `.on()` and `.off()` methods (Callbacks API).

### Common arguments

A lot of events receive the same type of objects as arguments: `position`, `$items`, and `relatives`.

**position:** Object with information about a current SLIDEE position. Properties:

```js
{
	cur: 200,  // Current SLIDEE position.
	dest: 300, // When in animation, this is the destination.
	end: 4000, // Max SLIDEE position - SLIDEE is at the end.
	start: 0   // Min SLIDEE position - SLIDEE is at the start.
}
```

**$items:** jQuery wrapped array of items. Empty when non-item based navigation is used.

**relatives:** This object provides indexes of items in SLIDEE relative to a visible view of a FRAME, as well as a bunch of other useful info. Properties:

```js
{
	activeItem: 3,    // Current active item index.
	activePage: 0,    // Current active page index.
	firstItem: 0,     // First completely visible item in a FRAME.
	centerItem: 2,    // Item lying in the center of a visible FRAME.
	lastItem: 4,      // Last completely visible item in a FRAME.
	frameSize: 940,   // FRAME size in a direction of a current sly.
	sbSize: 940,      // Scrollbar size in a direction of a current sly.
	handleSize: 157,  // Scrollbar handle size in a direction of a current sly.
	items: 30,        // Number of items.
	pages: 6,         // Number of pages.
	slideeSize: 5640  // SLIDEE size in a direction of a current sly.
}
```

## Events

#### load

Event triggered on first sly load, and after each **realod** method call.

```js
sly.on('load', function (position, $items, relatives) { ... });
```

**NOTE**: `position` argument in this event also contains an `old` property, specifying the position values before reload. The position object than looks like this:

```js
{
	cur: 100,
	dest: 100,
	end: 120,
	start: 0,
	old: {
		cur: 100,
		dest: 100,
		end: 100,
		start: 0
	}
}
```

---

#### active

Event triggered when new item has been activated.

```js
sly.on('active', function ($item) { ... });
```

---

#### change

Event triggered whenever a new position change has been requested. When dragging scrollbar handle or SLIDEE, this event is being triggered on each mouse move.

```js
sly.on('change', function (position, $items, relatives) { ... });
```

---

#### move

Event triggered on every frame of the animation, with a maximum frequency of 60 FPS.

```js
sly.on('move', function (position, $items, relatives) { ... });
```

---

#### moveStart

Event triggered on every move start (animation start, or pressing a RMB on draggable elements).

```js
sly.on('moveStart', function (position, $items, relatives) { ... });
```

---

#### moveEnd

Event triggered on every move end (animation end, or releasing a RMB when dragging).

```js
sly.on('moveEnd', function (position, $items, relatives) { ... });
```

---

#### cycleStart

Triggered on each cycle initialization, e.g. on sly load with cycling enabled, and every time you un-pause cycling by moving your mouse outside of the frame, or trigger the **cycle** method.

```js
sly.on('cycleStart', function (position, $items, relatives) { ... });
```

---

#### cycle

Triggered on each cycle right after the animation starts. It is essentially an equivalent of `moveStart` event, but triggered only when auto cycling.

```js
sly.on('cycle', function (position, $items, relatives) { ... });
```

---

#### cyclePause

Triggered when cycling has been paused, whether it was by mouse hovering over the FRAME, or by **pause** method.

```js
sly.on('cyclePause', function (position, $items, relatives) { ... });
```

## DOM Events

If you wish to use DOM events instead of the Callbacks API (not recommended), first of all you have to enable them with `domEvents` option. They are disabled by default, because they are slow, and ugly :)

```js
$('#frame').sly({
	...
	domEvents: 1,
	...
});
```

All DOM event names are prefixed with 'sly:', and triggered on FRAME. So binding a callback to `load` event would look like this:

```js
$('#frame').on('sly:load', function (event, position, $items, relatives) {});
```

Note that first argument in DOM event callback is always an Event object.