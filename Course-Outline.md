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

## Week 5

## Week 6

## Week 7

## Week 8