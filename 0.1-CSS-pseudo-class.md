## CSS pseudo-class

is a keyword added to a selector that specifies a special state of the selected element(s). For example, :hover can be used to change a button's color when the user hovers over it.

`div:hover {`

  `background-color: #F89B4D;`

`}`

## Syntax

`selector:pseudo-class {`

  `property: value;`

`}`

## Examples: focus

`/* Selects any <input> when focused */`

`input:focus {`

  `color: red;`

`}`

----------------------------------

`.red-input:focus {`

  `background: yellow;`

  `color: red;`
`}`

`.blue-input:focus {`

  `background: yellow;`

  `color: blue;`

`}`

[https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)