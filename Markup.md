![Terminology](http://darsain.github.com/sly/img/terminology.png?v=1)

Sly is being applied to a FRAME. SLIDEE is a first child of a FRAME. The content/items are than inside of a SLIDEE.

FRAME should have **no padding** in a corresponding sly direction (padding left & right for horizontal, and padding top & bottom for vertical navigation), and SLIDEE should have **no margin** in a corresponded sly direction (no margin left & right in horizontal, and no margin top & bottom in vertical mode). You can apply padding to SLIDEE, or margins to items (sly accounts for this), but do not use any other units than **pixels**, or you'll bork things.

In non-item based navigation, the content can be anything:

```html
<div id="frame">
	<div class="slidee">
		<h2>This in here...</h2>
		<p>...can be anything. <strong>Anything!</strong></p>
	</div>
</div>
```

Otherwise in item-based navigation, you need a strict list of items, like:

```html
<div id="frame">
	<ul class="slidee">
		<li></li> // Item
		<li></li> // Item
		<li></li> // Item
	</ul>
</div>
```

But the actual tags are not enforced. Dividitis is not discriminated :)

### Horizontal non-item based navigation!

In item based navigation, Sly re-sizes the SLIDEE to contain all of the items in it. In non-item based navigation, this doesn't happen. Content in such navigation can be anything of any layout, therefore Sly has no way of determining the final width of a SLIDEE.

This is not a problem in vertical mode, as SLIDEE fills the width of it's parent (FRAME), and than naturally adjusts it's height according to the content in it.

However, in horizontal non-item based navigation, you have to set the size (width) of the SLIDEE manually, otherwise SLIDEE size will always equal FRAME size, which means that there is nowhere to scroll.

I myself don't see a use case for this, but there has been a "bug reports" of this behavior, so I'm documenting it in here.

## Notable behaviors

+ When using item based navigation, you can go wild with your items. Each one can be of different size, and have different margins & paddings. Sly is smart, and can figure it out :)

+ When **forceCentered** item navigation is used, every item is considered to be a separate page. That's so the pages bar could render page button for each item.
Check the **forceCentered** horizontal examples in demo page. Also, the **nextPage** & **prevPage** methods in this case do the exact same thing as **next** & **prev** methods.

+ When margin of a first item (`margin-top` for vertical, `margin-left` for horizontal) is `0`, the last margin of last item is ignored,
and SLIDEE won't go past the last item border-box. That's so you don't have to fix last item margins with `li:last-child { margin-right: 0; }`, or class on last child to support older
browsers when you want only spaces between items, but not between first/last item and a FRAME border.