# Passmarked Wiki

Passmarked is a suite of tests that can be run against any page/website to identify issues with parity to most online tools like PageSpeed,Dareboost and SSL Labs in one package.

The `passmarked` terminal client is intended for use by developers to integrate into their workflow / CI Servers but also integrate into their own application that might need to test websites and provide realtime feedback.

## Installing

To install use *NPM*:

```bash
npm install -g passmarked
```

Test if installed correctly by running:

```bash
passmarked version
```

## API Methods

The module is also usable as NPM module by NodeJS by requiring as a library:

```javascript
var passmarked = require('passmarked');
```

### [Authentication](https://github.com/passmarked/passmarked/wiki/authentication)

Details on authentication to the API, what you need and where to get it from.

### [createReport](https://github.com/passmarked/passmarked/wiki/createReport)

Details on starting and monitoring a report on our platform using the `passmarked` API.

### [getReport](https://github.com/passmarked/passmarked/wiki/getReport)

Details to download a historical report from our datastore.

### [getWebsites](https://github.com/passmarked/passmarked/wiki/getWebsites)

Details on how to retrieve a list of registered websites that can be crawled by the configured token.

### [getProfile](https://github.com/passmarked/passmarked/wiki/getProfile)

Details on returning information of the user's profile

### [getBalance](https://github.com/passmarked/passmarked/wiki/getBalance)

Returns the current balance of credits that the token has access to.

