````
 "start": {
    "description": {
      "translate": "Give a sword to the Quest Giver."
    },
    "title": {
      "translate": "Gift Example"
    }
  }
````
`"translate"` can contain a String with format indicator. 

### New Line

`\n` starts a new line.

### Basic Format

These basic format options start with a `$()` and a $() indicating where it ends. 

**Example:**
````
"translate": "$(b)Give$() a sword to the Quest Giver."
````

`$(b)` **Bold**

`$(i)` _italic_

`$(u)` underline

`$(s)` strikethrough

### Color

The coloring format option start with a `$(#hexcode)` and a $() indicating where it ends. 

**Example:**
````
"translate": "You $(#8867DB)tamed$() a wolf!"
````

[Color Codes](https://htmlcolorcodes.com)