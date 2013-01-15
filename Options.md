###### Sly type

**horizontal:** `default: 0` Set to 1 to change the sly direction to horizontal.

**itemNav:** `default: null` Type of item based navigation logic. Can be:

+ *null*: Just a usual scrolling without item based navigation or snapping.
+ **basic**: Items in SLIDEE snap to FRAME edges.
+ **smart**: Same as basic, but activated item close to, or outside of the edge will be positioned to the opposite edge to help with further navigation.
+ **centered**: Activated items are positioned to the center of a visible frame when possible.
+ **forceCentered**: Active item is always centered, even when it is at the beginning or end of the SLIDEE (SLIDEE will be detached from FRAME borders). Also, every change in position activates item that is right now in the center of a FRAME.
With this navigation type, each item is considered to be a separate page.

***

###### Scrollbar

**scrollBar:** `default: null` Selector or DOM element for scrollbar container (scrollbar should have one child element representing scrollbar handle).

**dragHandle:** `default: 0` Set to `1` to enable dragging of a scrollbar handle.

**dynamicHandle:** `default: 0` Resize scrollbar handle to represent the relation between hidden and visible content. Leave `0` to leave it to CSS.

**minHandleSize:** `default: 50` Minimal size of a handle in pixels. Relevant only when **dynamicHandle** is enabled.

**clickBar:** `default: 0` Enables navigation by clicking on scrollbar.

**syncFactor:** `default: 0.50` Controls the smoothness/speed of a handle to SLIDEE synchronization animation. Floating point in range 0-1, where 1 = immediate, 0 = infinity.

***

###### Pages bar

**pagesBar:** `default: null` Selector or DOM element for pages bar container.

**pageBuilder:** Function that returns HTML for one page item. Arguments: `function (index) {}` (`index` starts at 0)

```js
// Default pageBuilder function
function (index) {
	return '<li>' + (index + 1) + '</li>';
},
```

***

###### Navigation buttons

**prev:** `default: null` Selector or DOM element for a "previous item" button. Irrelevant in non-item based navigation.

**next:** `default: null` Selector or DOM element for a "next item" button. Irrelevant in non-item based navigation.

**prevPage:** `default: null` Selector or DOM element for a "previous page" button.

**nextPage:** `default: null` Selector or DOM element for a "next page" button.

***

###### Automated cycling

**cycleBy:** `default: null` Enable automated cycling by `'items'`, or `'pages'`.

**cycleInterval:** `default: 5000` Number of milliseconds between cycles.

**pauseOnHover:** `default: 0` Pause cycling when mouse hovers over a FRAME.

**startPaused:** `default: 0` Set to "1" to start in paused state.

***

###### Mixed options

**scrollBy:** `default: 0` Enable mouse scrolling by this many **pixels**, or (in item-based navigation) **items**.

**dragging:** `default: 0` Enable navigation by dragging the SLIDEE.

**elasticBounds:** `default: 0` When dragging past limits, stretch them a little bit (like on smart-phones).

**speed:** `default: 0` Animations speed in milliseconds. Leave `0` to disable animations.

**easing:** `default: 'swing'` Animations easing. Can be `'linear'`, or `'swing'`. For more, install the [jQuery Easing plugin](http://gsgd.co.uk/sandbox/jquery/easing/).

**scrollSource:** `default: null` Selector or DOM element for catching the mouse scroll events. By default, FRAME is used.

**dragSource:** `default: null` Selector or DOM element for catching the mouse dragging events. By default, FRAME is used.

**startAt:** `default: 0` Starting offset in ***pixels** or (in item-based navigation) **items**. Items index starts at 0.

**keyboardNav:** `default: 0` Enable navigation with keyboard arrows (left & right for horizontal, up & down for vertical).

*Note: Keyboard navigation will disable page scrolling with keyboard arrows in a correspondent sly direction.*

**domEvents:** `default: 0` Enable DOM events if you wish to use them instead of Callbacks API (not recommended).

***

###### Classes

**draggedClass:** `default: 'dragged'` Class name for scrollbar handle, or SLIDEE when they are being dragged.

**activeClass:** `default: 'active'` Class name for active item.

**disabledClass:** `default: 'disabled'` Class name for disabled buttons. (e.g.: "Previous item" button when first item is selected)

## Changing defaults

All default options are stored in `jQuery.fn.sly.defaults` object. Modifying them is as easy as:

```js
jQuery.fn.sly.defaults.speed = 300;
jQuery.fn.sly.defaults.dragHandle = true;
```

You can also extend the default object with your modified options:

```js
jQuery.extend(jQuery.fn.sly.defaults, {
	speed: 300,
	dragHandle: true
});
```
Now all sly calls will have these values as default.