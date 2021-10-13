# Style Guide
Use this document as a guideline for how your code should look, we do try to always follow best practices so you should always be able to use the automatic code formatter built into Jetbrains IDEs `ctrl + alt + l`

## HTML

### Spacing

Indent code with two spaces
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

Line between element and content
```html
<span>
  content
</span>
```

***

Line between containers but not between elements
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

## Styling

Classes over inline styling

**_Incorrect:_**
```html
<span style="color:red">
  {{ errMsg }}
</span>
```

**_Correct:_**
```html
<span class="error">
  {{ errMsg }}
</span>
```

***

Class name should be for intent not outcome

**_Incorrect:_**
```html
<span class="red-text">
  {{ errMsg }}
</span>
```
Correct:
```html
<span class="error">
  {{ errMsg }}
</span>
```
