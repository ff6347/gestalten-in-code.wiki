
A PR for P5.js has to have the following files:  

- index.md (see example below)
- index.js (with your code)
- out.png (an image of the example in 500 × 500 px)
- thumb.png (a thumbnail of the out.png in 128 × 128 px)

The index.md for P5.js should look like this (elements in square brackets should be edited):  


    ---  
    layout: p5js
    author: [Max Mustermann]
    author-url: [https://my-homepage.tld]
    title: [My cool example]
    tags: [P5.js,[CATEGORY], [ADDITIONAL CATEGORIES], Law of Something]
    permalink: /[CATEGORY]/[my-title]/
    summary: [A short summary of my example used for the overview pages.]
    ---  
    
    Your additional explanation or even additional images come here!  
    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.  

    ![](path/to/another/image.png)  

Make sure that the [yaml frontmatter](https://jekyllrb.com/docs/frontmatter/) ist valid. For example wrong would be:

    ---
    layout:p5js
    ---

The right way is (just a single whitespace):  

    ---
    layout: p5js
    ---



The content of the the index.js file will be shown in a `div` called `sketch`. So a simple `index.js` could look like this:  

```js
var x = 0;
function setup() {
  var canvas = createCanvas(500, 500); // !this is important
  canvas.parent('sketch'); // !this as well
}

function draw() {
  ellispe(x, height/2, 10, 10);
  x++;
  if(x === width){
    x = 0;
  }
}

```

See the [raw source](https://raw.githubusercontent.com/fabianmoronzirfas/gestalten-in-code/master/color/p5js/hsb/index.md), the [folder on github](https://github.com/fabianmoronzirfas/gestalten-in-code/tree/master/color/p5js/hsb) and the [rendered page](https://interface.fh-potsdam.de/gestalten-in-code/form/hsb/) of the HSB example.  