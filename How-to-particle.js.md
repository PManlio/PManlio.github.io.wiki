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

Now, if you want to add more particles, open particles.js file and search 
```javascript
var num_particles = 200;
```
And set that variable to the value you want.

If you want to avoid that "sparky" animation of the particle, go down into the Particle.prototype.Update function and
```javascript
change from
this.Color = 'rgba(128,128,128,' + Math.random() + ')';

to
this.Color = 'rgba(128,128,128,0.4)';

or, if you don't want them to be opaque, just change to this
this.Color = 'rgb(128,128,128)';
```

I learned this script following [this](https://www.howtosolutions.net/2016/09/javascript-canvas-simple-particle-system/) guide, so if you want to learn more go check the link!

...And that's it!