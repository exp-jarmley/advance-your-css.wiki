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
- You'll need to colour the sun graphic yellow. To do this, take a look at the methods [here](http://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/)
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

**So, let’s use these to adjust the avatar image size for a larger device size. You figure what query feels right :)**

3. Next challenge: ensure the `.postcard-section` elements have the correct height at whatever breakpoint you think is best. We need to use the correct css property here. We don't want to give a fixed height as content may get larger and flow past the postcard side boundry. We need to set a minimum height that can get larger if the content needs. What would we use here?
4. Give the `.postcard-section-title` element a colour and font size (see design). Again, here we can use another macro query to start it at mobile size then adjust it outwards.
5. Now, to set the everything within `.postcard-section-headergroup` centrally, we will employ `flex`:
> "The Flexbox Layout (Flexible Box) module (currently a W3C Last Call Working Draft) aims at providing a more efficient way to lay out, align and distribute space among items in a container, even when their size is unknown and/or dynamic (thus the word "flex")." (Chris Coyier, [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

With Flex, you can adjust the way items flow by defining a flow property on the parent, so vertically (`flex-flow: column`) or horizontally (`flex-flow: row`).

We could set the `.postcard-section-headergroup` to column, so all items are flowing the right way. Then how would we set all items in the middle?
5. We can then give all `.postcard-section` elements a display of flex, so that the `.postcard-section-headergroup` will sit in the middle, and then we have a flex context for the message side that we can use next week.

## Week 5

This week, we're going to use [flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) in combination with media queries to refine the layout of the postcard front and to lay out the postcard back :)

[I have created a codepen demo you can play with](http://codepen.io/jackarmley/pen/JRkBkJ)

### The properties we will use:

- `display` Setting this to `flex` sets the display context to flex. To be applied to the parent element
- `flex-direction` Flex works on an axis (ie content will flow vertically or horizontally). Using flex-direction you have control of how it flows
- `align-items` align flex children prependicular to the flex axis
- `justify-content` align flex children along the flex axis
- `flex-grow` The space flex children take up along an axis is distributed automatically. Once their natural widths are taken into account, flex-grow dictates proportionally how the remaining space is shared between the children:
> "If all items have flex-grow set to 1, the remaining space in the container will be distributed equally to all children. If one of the children has a value of 2, the remaining space would take up twice as much space as the others (or it will try to, at least)." - CSS Tricks
- `flex-shrink` Similar to `flex-grow`. Proportionally how children should shrink once their natural widths are taken into account. Negative values won't work

### The challenge (carried over from week 4)

Using these properties, how do we:

- Center the children of `postcard-section-headergroup` both vertically and hoizontally? (these are `.postcard-section-title`, `.postcard-avatar` and `postcard-fliptrigger`).
- Center `.postcard-section-headergroup` within `.postcard-section--header`?
- Create two even columns from the `.postcard-message` and `.postcard-highlights` elements within `.postcard-section--message` for large screens only? When they are at small screen width we'd need them to stack on to of one another (there is a flex property listed above that is perfect for this ;) )

Bonus: Create the border between the two columns (do we need this for smaller screens? May want to check the designs). For this we can use [border](https://developer.mozilla.org/en/docs/Web/CSS/border).

## Week 6

This week, we'll refine the layout of the postcard back, concentrating largely on the styled list. Challenges are:

1. Position and style the blue stamp (remember, only for larger screens).
2. Create the border between the two columns (carried over from week 5). 
3. Size all the type correctly according to the designs. You'll notice that for some I haven't included mobile sizes - use your aesthetic judgement here!
4. Style the numbered list.

See how many challenges you can tackle. I can understand that you may still be completing the flexbox work from week 5 so we'll see how we go!


### Challenge 1: Blue stamp

The blue stamp is an svg file, so the methods we used in week 3 to position and colour it should apply the same (remember the `svg > * { fill: rebeccapurple;}` method).. Remember, it is positioned to the top and right of the `.postcard-highlights` element and is only relevent for larger screen sizes.

### Challegne 2:  Border between the two columns

For the border we can use [border](https://developer.mozilla.org/en/docs/Web/CSS/border). Remember, it is only relevent for larger screen sizes. Also bear in mind that borders can be applied to any side of an element, so use the markup you have! If you want to be super fancy and control the size of the border dashes you can use this [CSS gradients border trick](http://codepen.io/jackarmley/pen/gwJZVE).

### Challenge 3: Style that type!

Reference [the designs](https://github.com/exp-jarmley/advance-your-css/wiki/Design) to size the heading, message text and list text. If you find that - once in the browser - the type sizes feel wrong, then adjust by eye. Also, feel free to use different colours / fonts. You don't need to slavishly follow the design :)

### Challenge 4: Styling the list

Under the hood, this is a `<ol>` (ordered list) element, intended to show a list of items that make sense in a specific order. However, the numerals are beyond our stylistic control, so we need a little trickery here. Using `counter` properties is the key. To figure out how, take a read of Chris Coyier's article [Numbering in style](https://css-tricks.com/numbering-in-style/). Let's look at the details:	

#### Step 1: Setup and create the custom numerals
1. This list is intended to be reusable, therefore you should write the styles under the `//5. Components` comment.
2. We need to remove the browser-default numerals. We can use a property like `list-style` to do this, but take a look at what happens if you change the display property of each `.herolist-item`;)
3. Just like Chris's article, use a pseudo `:before` element, on the `.herolist-item` elements to create the numeral.
4. The numeral has a slightly larger text size than the list text itself. If you like the look of this, reference [the designs](https://github.com/exp-jarmley/advance-your-css/wiki/Design). If not, leave as-is.

#### Step 2: Style the numerals
Like in week 3, we will use absolute positioned elements layered together to make each numeral. They are like so:

- Positioning parent: `.herolist-item` (the list item)
- Bottom layer: `.herolist-item-icon` (the sun icon)
- Top layer `.herolist-item:before` (the numeral)

Things to bear in mind:

1. The sun and numeral have a specific size. Check the designs.
2. Once the sun and numeral are absolutely positioned, everything will shift up. Somewhere, a min height is needed. Also, the list text will shift left. How can we space this so it sits slighty away from the icon?
3. The list text will not be centered with the numeral. You can use flex here.
4. The numeral itself won't be centred. Again, you can use flex for this.
5. The sun can be coloured in the same way we did in week 3 (remember the `svg > * { fill: rebeccapurple;}` method).


## Week 7

Depending on where you are, you can either carry on with the challenges from Week 6 or tackle the buttons that flip the card.

There are two buttons, one inside `.postcard-section-headergroup` and one inside `.postcard-section--message`.

### Things to consider

- The button uses an svg `<use />` icon that sits before the text, similar to the `.herolist`. To style it, you can use the same techniuqes that you've used on the `.herolist` sun bullets.
- Both button share a lot of the same properties, so think about creating a shared ruleblock for `.postcard-fliptrigger`, then seeing what needs to change when the buttons are located on the front and back sides of the postcard.
- The svg icon can be coloured using the same technique you've used for the `.herolist` bullets and the avatar sun background.
- Why not try adding a nice effect to give the user feedback once they hover over the button?

## Week 8

This week we'll be adding the flip styles! To flip the card we'll need to keep 5 things in mind:

1. We want to ensure our flip styles only get applied if the user's browser supports 3d transforms. For this, we can use a [modernizr](https://modernizr.com/) `<html>` class .
2. We need to set the two postcard sides to absolutely positioned, so that they stack on top of one another (as they would in a physical postcard).
3. We need to apply properties to the `.postcard-flipper` element to give it faux 3d properties, otherwise the transiton will appear flat.
4. We need to utilize the `.is--flipped` modifier class that gets added to the `.postcard` element once a flip button is pressed, to add the styles to flip the card around.
5. We need to consider what media query this should take place from. This would presumably be the point at which your postcard goes from the small screen (mobile) layout to the larger screen (desktop) layout.

### Step 1: Keying off a modernizr class, and wrappign our whole 3d flip style block in the appropriate breakpoint

These styles are an enhancement, so should be defined after your existing postcard styles. I'd make a fresh style block at the comment we added in week 1: `//6d. 3d flip styles`.

Firstly, we can use modernizr to ensure the style only gets applied if the user's browser supports 3d transforms. Modernizr is a Javascript library that was installed as a gulp package when we ran `npm install`. It runs tiny tests against the browser to check for all manner of HTML, CSS and JS features then adds classes to the `<html />` tag so you can use those classes as style hooks. An example:

```
// Add a style for a paragraph tag that will only be applied
// if the browser doesn't support background-size
p {
  background-size: cover;
}
.no-backgroundsize {
 p {
   background: url('./kitten.jpg');
 }
}

// With the LESS & operator, this is even simpler.
// This produces the same output CSS
p {
 background-size: cover;
 .no-backgroundsize & {
   background: url('./kitten.jpg');
 }
}

```

This is far cleaner and easier to manage than the old way of writing styles in a way a specific browser wouldn't understand so it would ignore them. Before modernizr came along, this was the way we detected versions of ie and were able to work around their quirks. We used to have to use [conditional comments](http://www.quirksmode.org/css/condcom.html) for ie, or wierder hacks like [*property: value](http://www.webdevout.net/css-hacks#unrecommended-asterisk_prefix):

```
// Applies the color for IE 7 and below
p {
  *color: red;
}
```
Rather than coming prebaked with a set of tests, our gulp modernizr plugin will look for occurances of valid modernizr class names in any css/js file in our project and will generate a modernizr file with the matching tests.

We need a test for `CSS Transforms 3D`. Easiest way to find what name to use is to search for this on [the modernizr docs site](https://modernizr.com/download?setclasses):
1. Search in the "Type a browser feature" field for `CSS Transforms 3D`.
2. Click the resulting test and under "usage" you'll see the class name you need to use.

Start your style block with the relevent media query, the right within that the modernizr class. This will ensure this whole style block only gets applied at the relevent media query and only for browsers supporting 3d transforms. For example:

```
//6d. 3d flip styles
@media screen and(min-width: [Whatever media query you've chosen]) {
  .[the modernizr class to detect CSS Transforms 3D ] {
    // Styles here
  }
}
```

### Step 2: Getting our postcard sides 3D ready

If we imagine a physical postcard, what we need to do is stack both sides on top of each other, then spin the backside round so it is glued to the front:

- Ensure the `.postcard` has a relative position and a height, as this is the positioning context for both `.postcard-section` elements.
- Set both `.postcard-section` elements to be absolutely positioned. As they are set with a display of `flex`, they may shrink in width.
- The back `.postcard-section`, once stuck to the front will be the wrong way round. This will need to be rotated round so the front faces away from us. This involves [rotating it along it's Y-axis](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotateY)
- Consider whether `z-index` needs to be used to ensure the front of the postcard sits about the back.
- You may want to have the postcard sitting in the middle of the page. This would involve setting the appropriate centering `flex` propertues on the `<body />` tag. To ensure it is always at minimum the height of the viewport, why don't you try assigning it a `min-height` value using [viewport units?](https://developer.mozilla.org/en-US/docs/Web/CSS/length)

### Step 3: Prep for 3d

The positioning steps will ensure the postcard sits in the middle of the page and feels more postcard-like. However, there are some steps we need to take to get our postcard ready for the faux 3d effect. The way it's going to work is:

1. We will give some fake perspective between the `.postcard` element and the user. If we don't do this, the flip effect will appear flat. 
2. We will use the `.postcard-flipper` element to apply the initial flip properties. This ensures the `.postcard` parent element remains an anchored container. We will also apply a single property to each `.postcard-section` element to ensure we minimise memory usage during the flip.
3. When the flip button is clicked and the `.is--flipped` class is applied to `.postcard`, we'll rotate the whole `.postcard-flipper` element 180deg along it's Y-axis. When the button is clicked again, this rotate property will be removed so the flipper element will naturally rotate back to 0deg.
4. We'll use the CSS `transition` property to ensure this flipping effect happens over time.

#### Applying perspective

We will apply perspective to the `.postcard` element. Take a look at the [perspective property on MDN](https://developer.mozilla.org/en/docs/Web/CSS/perspective). You'll see that the higher the value, the farther away our virtual camera will get from the object that perspective is applied to. Once the flipping effect is working, we can adjust this to taste.

#### Minimising memory usage for the elements being flipped

Once we apply 3d properties to the `.postcard-flipper` element, both it's immediate children (the `.postcard-section` elements) will become faux 3d elements. When this happens, the browser will render them as a 3d plane with both sides having the same content. This is no use to us, as we'll only be seeing the front of each side. 

To do this, we can apply [backface-visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/backface-visibility) to each postcard-section element.

#### Making the flipper element 3D ready

We'll apply the following properties to the flipper element:

```
transform-origin: [value];
transform-style: [value];
```
[transform-origin](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-origin) changes where any transforms are made from. We need them to be from the center of the element
[transform-style](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-style) determines whether the children of this element are positioned in 3D-space or are flattened. We need them 3D!

#### Adding the flip!

You'll need to write a rule that rotates the flipper element round, when the `.is--flipped` element is applied to `.postcard`. 

To do this, we can use [rotateY](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotateY) as we did for each `.postcard-section`, or the longhand property [rotate3d](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotate3d).

However you do it, fhe flipper element should rotate around 180deg. I did this on the Y axis, but have a play!

#### Adding a transition

Finally, to ensure the flip happens over time, why not try using the [transition](https://developer.mozilla.org/en-US/docs/Web/CSS/transition) property on the flipper element?

MDN have a great guide called [using CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions) if you'd like to read up more.

That's it! Hopefully you should have a nice flippable postcard to show your mates and loved ones :)
 