# Image credits for Reveal JS

Automatically generate credits for images for presentations made with the [Reveal.js](https://github.com/hakimel/reveal.js) framework for HTML presentations.

## Installation

Copy credits.js to your presentation's `plugins` folder.

```html
<div class="reveal">
...your presentation
</div>
<script src="plugin/credits/credits.js"></script><!--or whatever path you chose-->
Reveal.initialize({
    ...
    plugins: [ RevealCredits ]
   });
```

After initialization, add image credits to any `<img>` tags in your presentation with the `data-credit` attribute.

`<img src="photo_of_me.jpg" data-credit="Photo by the author"/>`

`<img src="Barack_Obama.jpg" data-credit="Wikimedia Commons"/>`

`<img src="photo_of_me.jpg" data-credit="Photo by the author"/>`

You can even do HTML crimes:

`<img src="photo-with-a-cc-by-license.jpg" data-credit="Photo by a person whose image terms require me to link to their <a href='https://neocities.org'>website</a>">`

Then, anywhere in the presentation, add a div with the id #photocredits. The plugin will automatically populate the credits by page number.

The div is unstyled, but you may of course style it to match your presentation.

See a demo: [Live demo](https://rkaufman13.github.io/revealjs-image-credits/demo.html)