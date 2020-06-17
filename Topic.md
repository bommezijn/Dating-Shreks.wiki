_This topic was worked on by uxtothemax._

## What is Helmet?

Helmet is a collection of 11 middleware functions that set security-related HTTP response headers. With this module you can set up security measures for your website.

## Installing

To use Helmet, you'll need to install the module with the following code:

`$ npm install --save helmet`

## Using in code

To use Helmet in your code, create a seperate file named `helmet.js` or add the following code directly into your `index.js`:

```
const express = require('express');
const helmet = require('helmet');

const app = express();

app.use(helmet());
```

Or, if you already use express:

```
const helmet = require('helmet');

app.use(helmet());
```

## Default modules

Helmet consists of 11 different modules and 7 of them are included by default.

### dnsPrefetchControl

### frameguard

### hidePoweredBy

### hsts

### ieNoOpen

### noSniff


## Extra modules

The 4 remaining modules are not included by default, but you can still use these by simply adding them with `app.use(helmet.[moduleName]())`.

### contentSecurityPolicy

The `Content-Security-Policy` can protect your website against malicious injection of e.g. JavaScript, CSS and plugins.

### expectCt

The `Expect-CT` HTTP header tells browsers to expect Certificate Transparancy.

#### Certificate Transparancy


### permittedCrossDomainPolicies



### referrerPolicy

The `Referrer-Policy` HTTP header lets you control how Browsers set the `Referer` header.


____

### Sources
Expressjs.com. (n.d.). Security Best Practices for Express in Production. Retrieved June 15, 2020, from https://expressjs.com/en/advanced/best-practice-security.html#use-helmet

Svelte Master. (2019, October 12). Sapper - Add security with Helmet! [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=ghT6pMJ8aP4

Docs - Helmet. (n.d.). Retrieved June 15, 2020, from https://helmetjs.github.io/docs/

user2683. (2011, September 20). “Referer” or “referrer.” Retrieved June 16, 2020, from https://english.stackexchange.com/questions/42630/referer-or-referrer