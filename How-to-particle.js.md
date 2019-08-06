Welcome to particle.js wiki!

So, if you want to use my **particle.js** script, first download it (or copy it, do what you want) and put it in your JavaScript directory inside your project folder.

Then, inside the tag `<body>` your .html file write at its beginning this code:
```html
<canvas id="canvas"></canvas>
<div id="mydiv">my content</div>


<script src="./yourJSfolderName/particle.js"></script>
```
After this, go inside your .css file and write
```css
canvas {
    position: relative;
}
```
Then set your div with
```css
div#mydiv{
    position: absolute;
    top: anypercentageyouwant;
    bottom: anypercentageyouwant;
    width: x;
    height: y;
    /*and all the things you want...*/
}
```

...And that's it!