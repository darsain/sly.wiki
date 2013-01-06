## Beta

**v0.13.1** - Hot fix.

- Fixed jQuery's `event.which` not normalizing click events in <IE9, which basically disabled activation of items by clicking on them.

**v0.13.0** - Touch and stuff.

- Implemented touch events support.
- Added `.slyTo()` and `.slideBy()` methods for non-item based navigations.
- Added `.getPos()` and `.getRel()` methods for retrieving the current Sly state.
- Fixed `.destroy()` method not resetting everything.
- Minor speed optimization when removing `activeClass` from items.

**v0.12.0** - Implemented callbacks, and some API changes.

- New callbacks API providing better event driven interface than DOM events.
- New methods for callbacks API: `.on()` & `.off()`.
- Removed `returnInstance` argument. It is being replaced by a proper `Sly` class call alternative.
- Added `callbacksMap` argument to bind callbacks along with a plugin call before anything gets executed.
- Options `keyboardNav` & `keyboardNavByPages` merged into `keyboardNavBy` with possible values: `items`, or `pages`.
- New option `domEvents` that controls whether Sly triggers DOM events or not. Disabled by default.

**v0.11.0** - Added navigation by clicking on scrollbar.

- New option `clickBar` that enables this feature - disabled by default.

**v0.10.0** - Minor plugin rewrite with huge performance improvements.

- Implemented custom animation rendering with requestAnimationFrame (ditching jQuery.animate altogether).
- Support for GPU accelerated animations in browsers that support it (using translateX/Y instead of absolute positioning).
- Using tweesing instead of tweening animation when dragging scrollbar handle or SLIDEE.
- New option `syncFactor` controlling handle => SLIDEE synchronization tweesing speed.

Sly is now as smooth as possible!

![FPS before after](http://i.imgur.com/gx4RP.png)

**v0.9.7** - Tweaks, bug fixes, and improved cycling API.

**v0.9.6** - Added `.set()` method for changing options in runtime. Very limited though...

**v0.9.2-0.9.5** - Goofing around, tweaking and fixing.

**v0.9.1** - Automatron!

- Implemented automated cycling by *items* or *pages*. Hand full of new options with it.
- New methods `.cycle()`, `.pause()`, and `.toggle()`.

**v0.9.0** - First public version.