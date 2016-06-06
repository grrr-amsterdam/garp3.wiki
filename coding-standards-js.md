# Javascript

## General flow of operations

Recently, we adopted the handlers/enhancers pattern by Hidde De Vries. [Read about handlers and enhancers here](https://hiddedevries.nl/en/blog/2015-04-03-progressive-enhancement-with-handlers-and-enhancers).

Generally, anything should be either an enhancer or handler. If you follow this pattern you colleagues never have to search far for your module.

Speaking of modules: recent versions of the scaffold use actual ES6 modules:

```
import FlashMessage from './modules/flashmessage.js';
```

Make sure your code is self-contained in a single file whose name reflects its module name.

## ES6 

We use Ecmascript6, or 2015, or what have you.   
We encourage you learn it, and use its shiny features. As mentioned, recent versions of the scaffold use ES6 modules which neatly organise our modules.

