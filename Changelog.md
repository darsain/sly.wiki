**v1.0.0-rc.5** :: *27th Jan 2013*

- Smarter division into pages for item based navigations.
- Bug fixes.

**v1.0.0-rc.4** :: *25th Jan 2013*

- Fixed animated cycling broken in previous version. Whoops.

**v1.0.0-rc.3** :: *25th Jan 2013*

- Position object min/max property names renamed to start/end.
- Implemented `immediate` boolean argument for positioning methods. When `true`, SLIDEE will be re-positioned without animation.
- Bug fixes.

**v1.0.0-rc.2** :: *17th Jan 2013*

- Item's position object returned from `.getPos()` method in non-item based navigation now extended with item `size` property.

**v1.0.0-rc.1** :: *17th Jan 2013*

- Added `sly.jquery.json` for jQuery plugins registry.
- Extended `.getPos()` method to accept `item` argument, and return the passed item's position object.

**v1.0.0-rc** :: *15th Jan 2013*

- Option `drag` renamed to `dragging`. I'm sorry, ... my OCD.
- Restructured repository.
- Registered into Bower.
- Added proper build system with grunt.

## Beta

**v0.14.0** :: *15th Jan 2013*

- Implemented [Parallax API](https://github.com/Darsain/sly/wiki/Parallax).
- Increased path required for touch dragging initialization, so you can actually click items on touch devices when dragging is enabled.

**v0.13.1** :: *6th Jan 2013*

- Fixed jQuery's `event.which` not normalizing click events in <IE9, which basically disabled activation of items by clicking on them.

**v0.13.0** :: *5th Jan 2013*

- Implemented touch events support.
- Added `.slyTo()` and `.slideBy()` methods for non-item based navigations.
- Added `.getPos()` and `.getRel()` methods for retrieving the current Sly state.
- Fixed `.destroy()` method not resetting everything.
- Minor speed optimization when removing `activeClass` from items.

**v0.12.0** :: *4th Jan 2013*

- New callbacks API providing better event driven interface than DOM events.
- New methods for callbacks API: `.on()` & `.off()`.
- Removed `returnInstance` argument. It is being replaced by a proper `Sly` class call alternative.
- Added `callbacksMap` argument to bind callbacks along with a plugin call before anything gets executed.
- Options `keyboardNav` & `keyboardNavByPages` merged into `keyboardNavBy` with possible values: `items`, or `pages`.
- New option `domEvents` that controls whether Sly triggers DOM events or not. Disabled by default.

**v0.11.0** :: *22nd Dec 2012*

- Added navigation by clicking on scrollbar.
- New option `clickBar` that enables this feature - disabled by default.

**v0.10.0** :: *21st Dec 2012*

- Minor plugin rewrite with huge performance improvements.
- Implemented custom animation rendering with requestAnimationFrame (ditching jQuery.animate altogether).
- Support for GPU accelerated animations in browsers that support it (using translateX/Y instead of absolute positioning).
- Using tweesing instead of tweening animation when dragging scrollbar handle or SLIDEE.
- New option `syncFactor` controlling handle => SLIDEE synchronization tweesing speed.

Sly is now as smooth as possible!

![FPS before after](http://i.imgur.com/gx4RP.png)

**v0.9.7** :: *31st Oct 2012*

- Tweaks, bug fixes, and improved cycling API.

**v0.9.6** :: *19th Jul 2012*

- Added `.set()` method for changing options in runtime. Very limited though...

**v0.9.1-0.9.5** :: *13th Feb 2012* ~ *19th Jul 2012*

- Goofing around, tweaking and fixing.
- Implemented automated cycling.

**v0.9.0** :: *13th Feb 2012*

- First public version.