Running reports on [Passmarked](http://passmarked.com) requires credits, where 1 credit=1 page test. Users are awarded a set a of free credits every month when they signup. To increase this limit a plan must be purchased.

* [Parameters](#parameters)
* [Realtime Updates](#parameters)
* [Starting a report](#samples) from the [API](#curl), [Terminal](#terminal) or [NPM Module](#npm-module)

# Parameters

The `passmarked.getBalance` takes a few parameters which can be used to control what is run and how:

* **token** - The token to authenticate with the [Passmarked](http://passmarked.com) API.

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