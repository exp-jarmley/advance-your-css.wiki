# Advance Your CSS

8 weeks course. Making a flippable postcard

## Week 1
[week 1 styles.less](https://gist.github.com/exp-jarmley/f133a4a606e1e1f3f0c7b852840ae7a8)
- What are we going to build?
 	- An interactive postcard
 	- All the HTML and JS has been built for you so we can just ocncentrate on CSS
- How we are set up
	- Structure
	- What is npm and gulp?
- A crash course on CSS
	- What is specifity?
	- The anatomy of a ruleset 	
	- How we will write our CSS
- Start our project
	- Run NPM install
- Code time!
	- Use LESS and CSS comments to plan out out CSS file
	- Create LESS colour variables for all the colours we need
        - Add the `@font-face` rules necessary to bring all the custom typefaces in
        - Add our custom `font-family` to the `body` element

## Week 2
[week 2 styles.less](https://gist.github.com/exp-jarmley/f133a4a606e1e1f3f0c7b852840ae7a8#file-styles-week2-less)

- Create some rudimentary normalize styles to shave off things like margins and padding that browsers add to elements in slightly different ways
- Start on the front of the postcard! 
    - Set a width and a height for the front
    - Use the `background: {...}` property to bring the beach image in
    - Create the yellow border
    - Add your facebook avatar to the front

## Week 3

- Use svg `<use />` to bring in the sun icon to go behind the avatar
  - Hide the svg wrapper element. Thinking ITCSS this is a trump / layout class so where would this go?
- Replace the `avatar-2x` (400x400px) and `avatar` (200x200px) with your own facebook avatar using [pixlr for Chrome](https://chrome.google.com/webstore/detail/pixlr-editor/icmaknaampgiegkcjlimdiidlhopknpk?hl=en)
- Size the avatar with background to the correct size and  for mobile first and position the avatar in the center (see design notes)
  - The image isn't rounded. Check MDN for a CSS property that would allow you to make it round.
  - To layer the avatar image over the svg background and to position the avatar image in the middle you'll need to use
    - [Absolute positioning](https://developer.mozilla.org/en/docs/Web/CSS/position)
    - z-index (layering for absolute positioning elements)
    - Centering an absolutely positioned element using [negative margins](http://www.vanseodesign.com/blog/demo/vertical-centering/positioning-margins.php)
- Ensure the `.postcard-section-headergroup` element sits within the `.postcard-section` element. For this, we are going to use flexbox. This is a new CSS layout model. I'd suggest playing [Flexbox Froggy](http://flexboxfroggy.com/) to wrap your heads round the concepts

## Week 4

1. Grab the media query sizes from the wiki and create some variables with them. 
   - Em size for the viewport is always 16 as they are taken from outside `<body>` or `<html>` tags. 
   - To convert to em, we can employ some LESS math again (size/16) and also use a [LESS function](http://lesscss.org/functions/#misc-functions-unit). Functions are built-in to LESS and output values within the “value” part of a CSS prop/value pair. They come in the form of keywords with arguments ie: `function(@arg)`.
2. Now, we can create our first media query. Media queries use the `@` symbol, just like `@font-face`. While `@font-face` is storing a reference to a font-family you want to use, `@media` is asking the browser to behave differently depending on the condition you pass it.

In terms of `@media` the conditions are all based around the output device. 

Starting super basic, we could go:

```
@media screen {
p {
    Color: red;
  }	
}
@media print {
p {
    Color: blue
  }	
}
```

Here, we are asking the browser to color a paragraph red on a screen (which is any visual output: A monitor, a mobile device) and then blue if the webpage is printed.

For a long time, this was all we had, but around 2010 support for additional queries where you could pass in viewport width, viewport height, device orientation and later, device density started gaining traction. So, today we’ll be using these additional arguments to adjust our design for ever bigger screens. Here’s what these additional arguments look like:

```
@media screen and (min-width: 500px) {
  P {
    color: yellow;
  }	
}
```

That means, at any screen output with a minimum width of 500px, color a paragraph yellow.

Now, it used to be the case that you’d write all your rules then stick media queries at the bottom. However, with some less variables, somethign called “bubbling” and a gulp task called “combine mq” (which I’ll add next week), we can work at a more macro level, creating multiple queries in each rule block so that behaviour for each tiny piece is more tightly coupled. Eg: 


```
@smallTablet: unit(760/16,em);

/** 
* Without bubbling 
**/
p{
	color: red;
}
@media screen and(min-width: @smallTablet) {
  p {
    color: blue;
  }
}

/** 
* With bubbling 
**/
p{
  color: red;
  @media screen and(min-width: @smallTablet) {
    color: blue;
  } 
}
```

So, let’s use these to adjust the avatar image size for small tablet.



## Week 5

## Week 6

## Week 7

## Week 8