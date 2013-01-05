There is an event being triggered for almost any action sly does. You can manage callbacks for these events with `.on()` and `.off()` methods (Callbacks API).

### Common arguments

A lot of events receive the same type of objects as arguments: `position`, `$items`, and `relatives`.

**position:** Object with information about a current SLIDEE position. Properties:

```js
{
	cur: 200,  // current SLIDEE position
	dest: 300, // when in animation, this is the destination
	max: 4000, // maximum limit for SLIDEE position
	min: 0     // minimum limit for SLIDEE position
}
```

**$items:** jQuery wrapped array of items. Empty when non-item based navigation is used.

**relatives:** This object provides indexes of items in SLIDEE relative to a visible view of a FRAME, as well as a bunch of other useful info. Properties:

```js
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
	max: 120,
	min: 0,
	old: {
		cur: 100,
		dest: 100,
		max: 100,
		min: 0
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

#### moveStart

Event triggered on every move start (animation start, or pressing a RMB on draggable elements). This event receives a special argument `dragging`, that can be:

- `handle` when user is dragging a scrollbar handle.
- `slidee` when user is dragging a SLIDEE.
- `undefined` when the move is not initiated by dragging.

```js
sly.on('moveStart', function (position, $items, relatives, dragging) { ... });
```

---

#### move

Event triggered on every frame of the animation, with a maximum frequency of 60 FPS.

```js
sly.on('move', function (position, $items, relatives) { ... });
```

---

#### moveEnd

Event triggered on every move end (animation end, or releasing a RMB when dragging). This event receives a special argument `dragging`, that can be:

- `handle` when user was dragging a scrollbar handle.
- `slidee` when user was dragging a SLIDEE.
- `undefined` when the move was not initiated by dragging.

```js
sly.on('moveEnd', function (position, $items, relatives, dragging) { ... });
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

If you wish to use DOM events instead of the Callbacks API (not recommended), first of all you have to enable them with
`domEvents` option. They are disabled by default, because they are slow, and ugly :)

```js
$('#frame').sly({
	...
	domEvents: 1,
	...
});
```

All DOM event names are prefixed with 'sly:', and triggered on FRAME. So binding a callback to `load` event would look
like this:

```js
$('#frame').on('sly:load', function (event, position, $items, relatives) {});
```

Note that first argument in DOM event callback is always an Event object.