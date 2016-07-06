Websites can be registered [Passmarked](http://passmarked.com) to allow site wide tests with historical data.

* [Parameters](#parameters)
* [Response](#response)
* [Retrieving the list of registered websites](#samples) from the [API](#curl), [Terminal](#terminal) or [NPM Module](#npm-module)

# Parameters

The `passmarked.getWebsites` takes a token from [Passmarked](http://passmarked.com) which will be used to check the balance against. This token must be valid, to generate a new one:

Run:

```bash
passmarked connect
```

or head over to:

```bash
https://passmarked.com/grant
```

# Response

The response returned will contain the following:

* status = [ok/error] indicating whether the request was a success.
* item = JSON object with the balance information

The "item" property returned will be the following:

```javascript
{
  "available": 100,
  "used":      100,
  "count":     200
}
```

## Samples

### CURL

```bash
curl -X POST --data "token=<token>" https://api.passmarked.com/v2/websites
```

### Terminal:

```bash
passmarked websites [--format=json]
```

which will output something like:

```bash
Found 1 registered website(s) for token:
* example.com, 55 issues found
```

### NPM Module

```javascript
var passmarked = require('passmarked');

// create and run a report, waiting for it to finish
passmarked.getWebsites(<token>, function(err, balance) {

  console.error(err);
  console.dir(balance);

});
```