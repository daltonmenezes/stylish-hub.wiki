> Note: Only ```stylish-hub``` users can see slides on markdown files.

To add one or more slides, just add an empty **p** tag for each one with the following parameters:

### alt
Here you must specify the type of the content to be displayed, in that case **type:slide**.

### value
The key for your slide.

On Slideshare platform, when you click to share a slide and copy the iframe code, you can find your key as pointed as **{HERE}** on the following:

```html
<iframe src="//www.slideshare.net/slideshow/embed_code/key/{HERE}">
```

## Example
```html
<p alt="type:slide" value="J5OZ56ArQIpTT7"></p>
```
### Support
- Slideshare