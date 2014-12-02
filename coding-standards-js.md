# Javascript
## Structure
The following is about the structuring of front-end code. Please refrain from using a setup like this:
```
$(function() {
	// code for widget 1
});

$(function() {
	// code for widget 2
});

$(function() {
	// code for widget 3
});
```

All that repetition! Keep it simple, stupid, and write like this:
```
$(function() {
	// code for widget 1

	// code for widget 2

	// code for widget 3
});
```

Even better, organize your app in a namespace, with submodules. This keeps functionality neatly contained within its own module:
```
var amnesty = {
	widget1: {
	},
	widget2: {
	},
	widget3: {
	},
	init: function() {
		this.widget1.init();
		this.widget2.init();
		this.widget3.init();
	}
};

$(function() {
	amnesty.init();
});
```

Apply some common sense to this. Obviously there is no one-size-fits-all solution and that's okay. But above all: keep things organized and easy to extend, and try not to repeat code.
Comments
Write comments! By this I mean writing actual comments, but also writing so-called "self documenting code". 
The first point should be clear. Take some time to write something like this:

```
/**
 * The following widget does this and that. 
 * It acts upon DOM element <foo id="bar"> which is 
 * on the homepage and about page.
 */
```

That's it. Keep it readable and concise. Also, if you use a namespaced structure as proposed under Structure, it creates natural breaks that help make the code more readable.

Self documenting code means simply that your code is readable, and that you can take some meaning from it without having to look up documentation. 
In a nutshell, it means that this:

```
var priceBeforeTax = 12.50;
var priceAfterTax = priceBeforeTax * 1.21;
```

is better than this:

```
var a = 12.50;
var b = a * 1.21;
```

Obviously this is a very stupid example, but I hope you catch my drift. Too often I see snippets of code where the developer for some reason thought saving characters was more important than being clear.

Another thing I deem very important when considering self documenting code is jQuery variables. I generally prefer if variables containing jQuery objects start with a dollar-sign:

```
var $columns = $('.column');
var theActualDomElement = $columns[0];
```

Because jQuery objects are so close yet so far away from native DOM elements it's just plain annoying if you have to guess which you are dealing with. Save your fellow developer some confusion by making it plain what you mean.

Remember: especially in a world where Javascript minifyers can take out all comments in a tenth of a second it's better to be clear than concise.
Validation
Remember to validate your code using JSHint. 
Even better: automate it in your editor so you don't have to remember. See the Garp tech methodology document for info on installing JSHint. You shouldn't have to debug something the validator could have picked out.
Public API
The following is very subjective and will depend on the project and the way the code is written.
Try to think about your API when writing modules. It's often a good idea to have some public methods that can be used in callbacks, for instance. 
Consider a method that stretches a couple of columns to equal height:
```
$(function() {
	var $columns = $('.column');
var maxHeight = 0;
	$columns.each(function() {
		maxHeight = Math.max(maxHeight, $(this).height());
	});
	$columns.css('height', maxHeight);
});
```

The developer of this snippet probably thought his script should only run on pageload, and therefore he just popped all his code into a closure. Later on in the project, some AJAX is added that injects new columns into the DOM. The developers realize they must stretch all columns to equal height again after this, but have no way of executing the stretch code. This is because there is no public API. 
Always think about these things. How will a future developer use my code? What methods or properties should he have access to? 

On a related note: don't stuff too much functionality in one function. Keep functions concise and to the point, and communicate their responsibility in their name. Again: this way another widget might take advantage of small parts of your module without having to execute a whole bunch of stuff it doesn't care about.
Consider the API of this module that loads a feed of tweets:

```
var twitterFeed = {
	loadTweets: function(searchQuery) {
		$('<div class="twitter-container"></div>')
.appendTo($('body');
		$('.twitter-container').load(
			/* something that fetches tweets */
		);
	},
	init: function() {
		this.loadTweets('#grrr');
	}
};
```

What if at some point you want to load not the tweets matching "#grrr" but some other tweets? The only public method is loadTweets(), but that also adds the container DIV to the DOM! Executing loadTweets() again would append a new container, which is probably not what you want. 
We could change the public API to better match developer expectations and to make it easier to work with, just by moving some code around like this:
```
var twitterFeed = {
	createContainer: function() {
		$('<div class="twitter-container"></div>')
.appendTo($('body');
},
	loadTweets: function(searchQuery) {
		$('.twitter-container').load(
			/* something that fetches tweets */
		);
	},
	init: function() {
		this.createContainer();
		this.loadTweets('#grrr');
	}
};
```

The code has become more readable, the API easier to understand and above all: your code has become more accessible to your fellow developer.

