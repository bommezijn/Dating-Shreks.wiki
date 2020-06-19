_This topic was worked on by uxtothemax._

## What is Helmet?

Helmet is a collection of 11 middleware functions that set security-related HTTP response headers. With this module you can set up security measures for your website. I will walk you through all these functions and explain which ones I will use for our project.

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

When visiting a URL, the browser resolves the domain to the IP address. This process is called DNS. Browsers are able to prefetch an IP address in the background before the user clicks on a link, which improves performance. The downside is it can appear as if a user is visiting something they aren't visiting, thus violating the privacy of the user.

Browsers prefetch DNS by default and is disabled using this module:

`app.use(helmet.dnsPrefetchControl())`

### frameguard

Frameguard can prevent clickjacking attacks. These are attacks that trick the user into clicking something they don't want to click by putting invisible iframes over the actual content. For example:


![Helmet: Frameguard example](https://helmetjs.github.io/docs/frameguard/frameguard-malicious-shown.png)

_You want to see cute puppies, but accidentaly click on the invisible facepamphlet button._

Prevent anyone from putting a page in an iframe with the following code:

`app.use(frameguard({ action: 'deny' }))`

### hidePoweredBy

### hsts

### ieNoOpen

### noSniff


## Extra modules

The 4 remaining modules are not included by default, but you can still use these by simply adding them with `app.use(helmet.[moduleName]())`.

### contentSecurityPolicy

The `Content-Security-Policy` can protect your website against malicious injection of e.g. JavaScript, CSS and plugins.

### expectCt

The `Expect-CT` HTTP header tells browsers to expect Certificate Transparancy. Certificate Transparancy is a project by Google which fixes a few flaws in the SSL certificate system (the main cryptographic system for HTTPS connections). It is useful for websites where a user fills in personal data, like our dating app.

### permittedCrossDomainPolicies



### referrerPolicy

The `Referrer-Policy` HTTP header lets you control how Browsers set the `Referer` header.


## Used headers
I've used these headers for our dating app:

![helmet-headers-network](https://user-images.githubusercontent.com/64483507/85179953-749a8e00-b282-11ea-82fb-64e967042439.PNG)

This includes the `hidePoweredBy` module, but its function is to hide this header. When the header is visible, it looks like this (last line):

![helmet-headers-network-hide-powered-by](https://user-images.githubusercontent.com/64483507/85180195-14581c00-b283-11ea-85c6-9bb6d7c4fbdf.PNG)

____

### Sources
Expressjs.com. (n.d.). Security Best Practices for Express in Production. Retrieved June 15, 2020, from https://expressjs.com/en/advanced/best-practice-security.html#use-helmet

Svelte Master. (2019, October 12). Sapper - Add security with Helmet! [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=ghT6pMJ8aP4

Docs - Helmet. (n.d.). Retrieved June 15, 2020, from https://helmetjs.github.io/docs/

user2683. (2011, September 20). “Referer” or “referrer.” Retrieved June 16, 2020, from https://english.stackexchange.com/questions/42630/referer-or-referrer

X-DNS-Prefetch-Control. (2019, October 16). Retrieved June 17, 2020, from https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-DNS-Prefetch-Control

PowerCert Animated Videos. (2018, December 13). SSL, TLS, HTTP, HTTPS Explained [Video file]. In YouTube. Retrieved from https://www.youtube.com/watch?v=hExRDVZHhig

X-DNS-Prefetch-Control. (2019b, October 16). Retrieved June 17, 2020, from https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-DNS-Prefetch-Control

FreeCodeCamp.org. (n.d.). freeCodeCamp.org. Retrieved June 17, 2020, from https://www.freecodecamp.org/learn/information-security-and-quality-assurance/information-security-with-helmetjs

Dylan Israel. (2019, October 15). Information Security with HelmetJS with FreeCodeCamp | Dylan Israel. Retrieved June 17, 2020, from https://www.youtube.com/watch?v=rYVW4tIVII0