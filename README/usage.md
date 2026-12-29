Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-featherlight
```

and have the pages render `head/css` of [module-css-bundler](https://github.com/faetools/module-css-bundler) and `footer/js` of [module-js-bundler](https://github.com/faetools/module-js-bundler), as the [example site](exampleSite/layouts/_default/baseof.html) does.

Then a link with the `data-featherlight` attribute opens a lightbox:

```html
<a href="puppy.jpg" data-featherlight="image">An image</a>
<a href="#" data-featherlight="#mylightbox">An element of the page</a>
<a href="#" data-featherlight="other.html .content">A part of another page</a>

<div id="mylightbox" class="lightbox">Only shown in the lightbox.</div>
```

The module does not hide the element until then. Add a rule for that to the site's styles, for `.lightbox` say, as the example site does:

```css
.lightbox {
	display: none;
}
```

The [example site](exampleSite/layouts/shortcodes/usage.html) shows every way to open one.
