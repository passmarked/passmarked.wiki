Running reports on [Passmarked](http://passmarked.com) requires credits, where 1 credit=1 page test. Users are awarded a set a of free credits every month when they signup. To increase this limit a plan must be purchased.

* [Parameters](#parameters)
* [Response](#response)
* [Retrieving current balance](#samples) from the [API](#curl), [Terminal](#terminal) or [NPM Module](#npm-module)

# Parameters

The `passmarked.getBalance` takes a token from [Passmarked](http://passmarked.com) which will be used to check the balance against. This token must be valid, to generate a new one:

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
curl -X POST --data "token=<token>" https://api.passmarked.com/v1/balance
```

### Terminal:

```bash
passmarked balance [--format=json]
```

which will output something like:

```bash
4563 credits available from 5000 for the month
```

### NPM Module

```javascript
var passmarked = require('passmarked');

// create and run a report, waiting for it to finish
passmarked. getBalance(token, function(err, balance) {

  console.error(err);
  console.dir(balance);

});
```