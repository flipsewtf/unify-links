# UnifyLinks

This is a plugin to unify the design and style of Legacy and NPF Tumblr link blocks using JS, HTML, and CSS.

This is an example of the output for both Legacy and NPF:

![Screenshot of UnifyLinks](https://raw.githubusercontent.com/flipsewtf/Tumblr/main/Plugins/UnifyLinks/unify_links.jpg)

_Link poster not displayed here. You can utilise CSS grid and grid-area to manipulate positions of layers and divs._

## Features

- Converts Tumblr NPF link blocks to custom-styled link blocks
- Shows title, site name, and description
- Optional link poster support
- Respects your "open links in new tab" account setting
- Smooth arrow animation on hover
- Fully accessible (ARIA labels included)

## Installation

> [!IMPORTANT]  
> <strong>Credit in your theme's code or credits page is required.</strong>

### Javascript

Place the script somewhere before `</body>` using a `<script>` tag.  
Upload it via Tumblr theme assets — do **not** insert the script directly in your theme, as the Tumblr preview window may not handle it properly.

```html
<script src="unify_links.js"></script>
```

## HTML

Replace the Legacy link block with the HTML from `unify_links.html`

## CSS

Use the `unify_links.css` CSS to style it.
Comments in the CSS should help you understand the structure.
Use Chrome DevTools / Firefox Inspector to tweak styles if needed.

The `.link-poster` class only renders when a post has a thumbnail — style it as a background layer, or use CSS grid and `grid-area` to reposition it relative to the title and description.

## Comments

Compatibility with Infinite Scroll is not guaranteed; I do not provide support for it.
