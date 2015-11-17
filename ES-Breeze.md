#SASS Styleguide

##Philosophy
Subscribing to a component-driven methodology allows us to step back and observe our application as a complex being made up of many parts. Brad Frost eloquently describes this practice through his metaphor of [Atomic Design](http://atomicdesign.bradfrost.com/chapter-2/).

## Naming Conventions
Naming conventions consist of structured class names and meaningful hyphens (i.e., not using hyphens merely to separate words). This is to help work around the current limits of applying CSS to the DOM (i.e., the lack of style encapsulation) and to better communicate the relationships between classes.

### JavaScript
syntax: `js-<targetName>`

JavaScript-specific classes reduce the risk that changing the structure or theme of components will inadvertently affect any required JavaScript behaviour and complex functionality. It is not neccesarry to use them in every case, just think of them as a tool in your utility belt. If you are creating a class, which you dont intend to use for styling, but instead only as a selector in JavaScript, you should probably be adding the js- prefix. In practice this looks like this:
```
<a href="/login" class="btn js-login"></a>
```
_Again, JavaScript-specific classes should not. be. styled._

###Nesting
Nesting is useful but don't get crazy with it or it actually makes your code _harder_ to read. Some good rules of thumb are:

* Use sparingly.
* Never go more than 1 level deep.
* Pseudo-classes are great candidates for nesting.

[Read this post](http://thesassway.com/intermediate/avoid-nested-selectors-for-more-modular-css) for a great explanation of how to utilize nesting properly.


###Components
Syntax: `<componentName>[--modifierName|-descendantName]`

Component driven development offers several benefits when reading and writing HTML and CSS:
It helps to distinguish between the classes for the root of the component, descendant elements, and modifications. It keeps the specificity of selectors low. It helps to decouple presentation semantics from document semantics. You can think of components as custom elements that enclose specific semantics, styling, and behaviour.

_**ComponentName**_

The component's name must be written in camel case.
```
.myComponent { /* … */ }
<article class="myComponent">
  …
</article>
```

_**componentName--modifierName**_

A component modifier is a class that modifies the presentation of the base component in some form. Modifier names must be written in camel case and be separated from the component name by two hyphens. The class should be included in the HTML in addition to the base component class.
```
/* Primary button */
.table { /* … */ }
/* Secondary button style */
.table--fat { /* … */ }
<table class="table table--fat">…</button>
```

_**componentName-descendantName**_

A component descendant is a class that is attached to a descendant node of a component. It's responsible for applying presentation directly to the descendant on behalf of a particular component. Descendant names must be written in camel case.
```
<article class="comment">
  <header class="comment-header">
    <img class="comment-avatar" src="{$src}" alt="{$alt}">
    …
  </header>
  <div class="comment-body">
    …
  </div>
</article>
```

_**componentName.is-stateOfComponent**_

Use is-stateName for state-based modifications of components. The state name must be Camel case. Never style these classes directly; they should always be used as an adjoining class.
JS can add/remove these classes. This means that the same state names can be used in multiple contexts, but every component must define its own styles for the state (as they are scoped to the component).
```
.comment { /* … */ }
.comment.is-expanded { /* … */ }
<article class="comment is-expanded">
  …
</article>
```

###Variables
We've left out a strict variable naming convention but have a few simple guidelines to suggest.
Syntax: `[special-]<property>-<value>[--componentName]`

Examples:
```
$base-line-height; //`base-` identifies this as a special value we can build upon. `-line-height` denotes the property we're modifying.
$font-size-large; //Again <property> = `font-size`. -<value> = `-large`
```

###Font Sizes
To make font sizes easy to remember, we've created a scale.
```
$font-size-smaller
$font-size-small
$font-size-base //16px
$font-size-large
$font-size-larger
$font-size-largest
```

###Quotes

Quotes are optional in CSS. We use double quotes as it is visually clearer that the string is not a selector or a style property.
```
// Right:
background-image: url("/img/you.jpg");
font-family: "Helvetica Neue Light", "Helvetica Neue", Helvetica, Arial;

// Wrong:
background-image: url(/img/you.jpg);
font-family: Helvetica Neue Light, Helvetica Neue, Helvetica, Arial;
```

###Performance
**Specificity**

Although in the name (cascading style sheets) cascading can introduce unnecessary performance overhead for applying styles.

Take the following example:
`ul.user-list li span a:hover { color: red; }`

Styles are resolved during the renderer's layout pass. The selectors are resolved right to left, exiting when it has been detected the selector does not match. Therefore, in this example every a tag has to be inspected to see if it resides inside a span and a list. As you can imagine this requires a lot of DOM walking and and for large documents can cause a significant increase in the layout time. For further reading checkout: https://developers.google.com/speed/docs/best-practices/rendering#UseEfficientCSSSelectors

If we know we want to give all a elements inside the .user-list red on hover we can simplify this style to:
```
.user-list > a:hover {
  color: red;
}
```
If we want to only style specific a elements inside .user-list we can give them a specific class:
```
.user-list > .link-primary:hover {
  color: red;
}
```

***

###Reference: 
* http://csswizardry.com/2014/03/naming-ui-components-in-oocss/
* http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/
* http://sass-guidelin.es/
* http://thesassway.com/intermediate/avoid-nested-selectors-for-more-modular-css
* https://smacss.com/