# CSS Coding Standards
**Author: Mattijs Bliek**

# General
- Never use IDs in CSS, ever. They have no advantage over classes (anything you can do with an ID, you can do with a class), they cannot be reused, and their specificity is way, way too high. Even an infinite number of chained classes will not trump the specificity of one ID.
- Do not nest selectors unnecessarily. If `.header-nav {}` will work, never use `.header .header-nav {};` to do so will literally double the specificity of the selector without any benefit.
- Do not qualify selectors unless you have a compelling reason to do so. If `.nav {}` will work, do not use `ul.nav {};` to do so would limit the places you can use the .nav class, but it also increases the specificity of the selector, again, with no real gain.
- If you absolutely have to increase specificity, double the class name. For example: `.button.button` is twice as specific as `.button`. If you feel a bit dirty doing this consider it a good sign.
- Never couple javascript and css. If you need a class as an anchor for your javascript, prepend it with `.js`. Example: `<a class="js-toggle-lightbox">View large image</a>`.

# Writing style
- Write single line css, except when lines get above 80 characters. If this happens, split up css per block according to the blocks defined below underneath 'Property order'.
- If you break to multiple lines, the first line is for the selector only.
- 80 characters line length, safe to ignore when needed (e.g. gradient syntax)
- Values are preceded by a space (`display: block` not `display:block`)
- Insert a space after a selector (`.selector { ... }`)
- Breakpoints on a new line
- Use tabs with a tabwidth of 4 spaces.
- Use spaces if you want to align things.
- Never more than one pair of open/close curly braces on a line

**Incorrect**
```scss
.element{ padding:20px;
	@include bp-min($small){ padding:40px; }}
```

**Correct**
```scss
.element {
	padding: 20px;
	@include bp-min($small) { 
		padding: 40px;
	}
}
```

# Naming things
- Everything lowercase, always.
- Multiple words are separated by a dash (e.g. `block-link`, not `block_link`)
- Shortest name possible, while still being descriptive. So not `.picture`, but `.profile-picture`. Maybe even `.comment-author-profile-picture` if it's a huge project.
- No abbreviations. Don't shorten 'image' to 'img' since there is no clear rule on common abbreviations.

# Property order
- Sass @extends
- Positioning (z-index, position, float etc.)
- Box model (box-sizing, display, width/height, margin, padding, border etc.)
- Colors (background, color)
- Fonts (font-family, line-height, text-decoration etc.)
- Transitions and transforms
- Various (box-shadow etc.)

**Example**

```scss
.module--variation {
	@extend %module; position: absolute; top: 50%; left: 50%;
	display: block; width: 200px; height: 200px; margin: -100px 0 0 -100px;
	@include bp-min($small) {
		width: 400px; margin-left: -100px;
	}
}
```

# Modular CSS (SmaCSS/OOCSS)

Break your css up into small modules. Let's say you have a page containing a list of events. You could just put a class on the list and take it from there. When you want one of the events to appear outside of the list however, you have a problem. Modular CSS is meant to prevent these problems, by having you write code which may not always be shorter, but is much more reusable.

### A module is a file
If you have a module called `.event`, there should be a corresponding `_event.scss` file.

### Every selector in a module should start with the module name.
In the file `_event.scss`, all selectors should start with `.event`. Using other module selectors would prevent you from swapping out that module for another one at a later time.

**Incorrect**
```html
  <ul class="block-list">
    <li><article class="event">
    ...
    </article></li>
  </ul>
```
```scss
/* Block list module */
.block-list { padding: 20px; background: #ddd; }
.block-list .event { margin-bottom: 30px; }
```

**Correct**
```html
  <ul class="block-list">
    <li><article class="event block-list__item">
    ...
    </article></li>
  </ul>
```
```scss
/* Block list module */
.block-list { padding: 20px; background: #ddd; }
.block-list__item { margin-bottom: 30px; }
```

### Dividing up modules
If you find that there is a module inside another module which can be **independently re-used**, refactor it to its own module. Let's say you have a glass of beer. Instead of having the beer as a child of the glass, it's much better to have the beer as a separate module. That way you can re-use it, say in a pitcher instead of the glass.

If you need to tell the beer that it can't be higher than 200px because otherwise it will spill over, you can create a `glass__contents` child and apply the styling to that. This way, if you later swap the beer for milk, the milk will adhere to the same rule. Whereas if you put the beer in a pitcher, it's not restricted to the 200px limit.

**Incorrect**
```html

  <div class="glass">
    <div class="glass__beer">
    ...
    </div>
  </div>
```

**Correct**
```html

  <div class="glass">
    <div class="glass__contents beer">
    ...
    </div>
  </div>
```

*When in doubt, split up the module*

### Only use extend if you really have to, and never extend outside of a module.
Do not use Sass' extend function across modules. This will couple them and thus styles will cascade. The goal of modular css is to prevent this and keep each module independent.

Extends in general make your code more complex and can lead to code bloat if used incorrectly. Therefore refrain from extending as much as possible.

### Nesting modules
Nesting modules is allowed, for example:
```html

  <div class="glass">
    <div class="glass__contents beer">
    ...
    </div>
  </div>
```

*Please adhere to these rules:*
- Neither module name can appear in the file of the other module (see 'Every selector in a module should start with the module name' above).
- The outer module controls positioning. If you have a button in the top right corner of an image, setting the position inside the button module will prevent its reuse elsewhere. Create an image__button or image__anchor selector to control positioning.

# BEM (Block Element Modifier)
BEM–meaning block, element, modifier–is a front-end naming methodology thought up by the guys at [Yandex](http://www.yandex.ru/). It is a smart way of naming your CSS classes to give them more transparency and meaning to other developers. They are far more strict and informative, which makes the BEM naming convention ideal for teams of developers on larger projects that might last a while.

It is important to note that we use a naming scheme based on BEM, but [honed by Nicolas Gallagher](http://nicolasgallagher.com/about-html-semantics-front-end-architecture/).

```css
.block {}
.block__element {}
.block--modifier {}
```

- `.block` represents the higher level of an abstraction or component.
- `.block__element` represents a descendent of `.block` that helps form `.block` as a whole.
- `.block--modifier` represents a different state or version of `.block`.

### Example

**HTML**
```html
<article class="event">
  <figure class="event__image">
    ...
  </figure>
  <h1 class="event__title">Title here</h1>
  <div class="event__description">
    ...
  </div>
</article>
```

**CSS**

```css
.event { padding: 20px; background: #ddd; }
.event__image { float: left; margin-left: -100px; }
.event__title { margin-bottom: 1em; font-size: 3em; }
.event__description { ... }
```

### Modules can only contain BEM and tag selectors
Outside of the block, element, modifier selectors, you can only use tag selectors (e.g. `.event li`).

To clarify: you cannot have `.event` and `.event-list` in the same module/file, since `.event-list` is not a child or modifier of `.event`.

### Child elements can only be one level deep
If a child is nested multiple levels deep, it still references only the top module in it's name. For example `.event__figure` and `.event__image` are both children of `.event`.

Do not write nested selectors like so:
```css
.event__figure__image
```

### Only use a single modifier per selector
Using multiple modifiers would lead to the styles for the modifiers becoming coupled, and thus imply that they have a relationship with each other. If this is the case, they should be refactored to a single joined modifier. If this is not the case, use two separate classes in your html.

**Incorrect**
```html
  <figure class="event__image--tall--indented">
    ...
  </figure>
```

**Correct**
```html
  <figure class="event__image--tall event__image--indented">
    ...
  </figure>
```

# States
Your element might have states, such as 'active', or 'hidden'. State classes always start with `is-` and do not contain the module parents' name.

*HTML*
```html
<div class="lightbox is-active">...</div>
```

*CSS*
```css
.lightbox { display: none; width: 80%; height: 80%; box-shadow: 0 0 10px rgba(0,0,0,0.5); }
.lightbox.is-active { display: block; }
```


# Further reading
- [OOCSS](http://oocss.org/)
- [SmaCSS](https://smacss.com/)
- [BEM](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)