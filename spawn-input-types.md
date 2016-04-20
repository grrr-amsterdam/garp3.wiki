# Spawn input types

For a more complete overview of the various properties that inputs can have, see the separate chapter on [Spawn input properties](spawn-input-properties).

### text

Text fields are the default fields, which means that if you provide no type argument for an input field, it is assumed you want to store plain text.
This text cannot contain any html or formatting, and can be used in any context. Of course it’s utf-8 encoded, so it will probably contain non standard ASCII characters.

What you need at least:
```
"inputs": {
	"name": {}
}
```

Since the text type is assumed by default, it need not be provided. This will result in an unlimited, multiple lined text field, stored as a MySql TEXT column.

If you want to get fancy:
```
"inputs": {
	"name": {
		"type": "text",
		"maxLength": 124,
		"label": "Your name",
		"info": "Please use your real name"
	}
}
```

Setting the maxLength to 124 or less will result in a limited, single-line input field in the cms. Setting it to 255 or less will result in a VARCHAR column in MySql and will thus be more efficient than not limiting it.



### html
An ‘html’ type input field contains formatted text. If its rich property is true (default), also inline images, videos, lists and custom embeds.

This will render an old-style rich text editor. We also support the recommended CKEditor. In that case, specify `"wysiwyg": true` or `"wysiwyg: "rich"`. [For more info, look here.](ckeditor)

The boolean rich parameter indicates whether this field has fancy formatting features enabled in the cms:
```
"inputs": {
	"my_sad_story": {
		"type": "html",
		"rich": false
}
}
```
Inputs without a provided type, of which the name ends in ‘description’, will be assumed to be html.


### email
This input only allows valid email addresses.
Inputs without a provided type, of which the name ends in ‘email’, will be assumed to be email.


### url
This input only allows valid url’s, whether it be http, other protocols, or a mailto reference.
Inputs without a provided type, of which the name ends in ‘url’, will be assumed to be url.


### numeric  |  integers ‘n floats
What you need at least:

```
"inputs": {
	"my_favorite_number": {
		"type": "numeric"
}
}
```

Without any configuration, this will create an input suitable for an int. If you need to store a floating point value, you can set float to true.


If you want to store floating point values:

```
"inputs": {
	"my_favorite_number": {
		"type": "numeric",
		"float": true
	}
}
```

If you want to store signed numbers:

```
"inputs": {
	"my_favorite_number": {
		"type": "numeric",
		"unsigned": false
	}
}
```

Inputs without a provided type, of which the name ends in ‘id’, will be assumed to be numeric.

### checkbox  |  a boolean value
A checkbox type input field obviously yields a checkbox in the cms, and is stored as TINYINT in the database. As user input can not be detected, it can’t be made required. But you can set a default value for it.

```
"inputs": {
	"whether_i_would_like_spam": {
		"type": "checkbox",
		"default": false
	}
}
```

### datetime  |  a combined date and time value
[...]

### date
[...]
Inputs without a provided type, of which the name ends in ‘date’, will be assumed to be date.

### time
[...]
Inputs without a provided type, of which the name ends in ‘time’, will be assumed to be time.


### enum  |  selecting a value from a static list of options
What you need at least:

```
"inputs": {
	"favorite_sauce": {
		"type": "enum",
		"options": ["aioli", "habanero sauce", "piccalilli"]
	}
}
```

The sauce names will be displayed in the cms dropdown selector, as well as be used as enum option value in the database.


If you want to get fancy:

```
"inputs": {
	"favorite_sauce": {
		"type": "enum",
		"options": {
                "AI": "aioli",
                "HA": "habanero sauce",
                "PI": "piccalilli"
            },
            "maxLength": 14,
            "label": "My favorite sauce",
            "default: "AI"
        }
}
```

The sauce names will be displayed in the cms dropdown selector, but the 2 letter sauce code will be stored as the enum value in the database.