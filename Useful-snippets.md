##@font-face definition

```
@font-face {
    font-family: 'jenna_sueregular';
    src: url('jennasue-webfont.woff2') format('woff2'),
         url('jennasue-webfont.woff') format('woff');
    font-weight: normal;
    font-style: normal;

}
```

##@media query bubbling in LESS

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