Use this document as a guideline for how your code should look, we do try to always follow best practices so you should always be able to use the automatic code formatter built into Jetbrains IDEs `ctrl + alt + l`

## HyperText Markup Language (HTML)
These styling rules must be applied to all HTML based work including, but not limited to, Ionic and Vuetify.

### Spacing

***

#### Indent with two spaces
```html
<body>

..<div>

....<span>
......content
....</span>

..</div>

</body>
```

***

#### Line between element and attributes
_Even when the attribute has no value_
```html
<span
  class="success"
  id="testSpan"
  large
  v-if="true"
>
  content
</span>
```

***

#### Line between element open tag and close tag
_Even when no content between element open tag and close tag_
```html
<span>
</span>
```

***

#### Line between element and content
```html
<span>
  content
</span>
```

***

#### Empty line between containers but not between elements
```html
<body>

  <div>

    <span>
      one
    </span>
    <span>
      two
    </span>

  </div>
  <div>

    <span>
      three
    </span>
    <span>
      four
    </span>

  </div>

</body>
```

### Styling

***

#### Classes over inline styling

**_Incorrect:_**
```html
<span
  style="color:red"
>
  {{ errMsg }}
</span>
```

**_Correct:_**
```html
<span
  class="error"
>
  {{ errMsg }}
</span>
```

***

#### Class name should be for intent not outcome

**_Incorrect:_**
```html
<span
  class="red-text"
>
  {{ errMsg }}
</span>
```
Correct:
```html
<span
  class="error"
>
  {{ errMsg }}
</span>
```

## Syntactically Awesome Style Sheets (Sass)
https://sass-lang.com/documentation
We use the Scassy CSS (SCSS) variation of Sass

### Comments

Every modifier group must have a comment explaining its intended use
```SCSS
/* A container that will house a field validation error message, normally immediately follows the field input element */
span.field-validation-error
{
  color: red;
}
```

### Naming

Class name should be for intent not outcome

**_Incorrect:_**
```scss
/* A container that will house a field validation error message, normally immediately follows the field input element */
span.red-text
{
  color: red;
}
```
**_Correct:_**
```scss
/* A container that will house a field validation error message, normally immediately follows the field input element */
span.field-validation-error
{
  color: red;
}
```

### Spacing
Indent with two spaces
```SCSS
/* A container that will house a field validation error message, normally immediately follows the field input element */
span.field-validation-error
{
..color: red;
}
```

Every style modifier must be on a new line
```SCSS
/* A container that will house a field validation error message, normally immediately follows the field input element */
span.field-validation-error
{
  color: red;
  font-size: small;
}
```

Space between sub groups and style modifiers, style modifiers before sub groups
```SCSS
/* A container that will house a field validation error message, normally immediately follows the field input element */
span.field-validation-error
{
  color: red;
  font-size: small;
  
  /* A hyperlink inside of the error message */
  a
  {
    color: darkred;
  }
  
  /* An icon inside of the error message */
  i.icon
  {
    color: darkred;
  }
}
```

## Typescript
Try to use typescript over javascript wherever possible

## Javascript
Only use Javascript if typescript is not available, like in legacy systems

## Golang
We use the functional paradigm instead of Object-Oriented-Programming (OOP), it is pretty common for Golang but does go against the norm of programming in general. The reason we use it is because it has many advantages over OOP especially considering the growing popularity of serverless functions.