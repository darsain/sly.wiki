![Terminology](http://darsain.github.com/sly/img/terminology.png?v=1)

Sly is being applied to a FRAME. SLIDEE is a first child of a FRAME. The content/items are than inside of a SLIDEE.

FRAME should have **no padding** in a corresponding sly direction (padding left & right for horizontal, and padding top & bottom for vertical navigation), and SLIDEE should have **no margin** in a corresponded sly direction (margin left & right for horizontal, and margin top & bottom for vertical navigation). You can apply padding to SLIDEE, or margins to items (sly accounts for this), but do not use any other units than **pixels**, or you'll bork things.

If you are not using one of the item based navigation types, the content can be anything:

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