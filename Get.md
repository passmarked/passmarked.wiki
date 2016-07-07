Running reports on [Passmarked](http://passmarked.com) adds them to our datastore which can be queried anytime. Any report run through the system has a *UID* which can be used to reference them.

* [Parameters](#parameters)
* [Response](#response)
* [Retrieving current balance](#samples) from the [API](#curl), [Terminal](#terminal) or [NPM Module](#npm-module)

# Parameters

The `passmarked.get` takes a token from [Passmarked](http://passmarked.com) which will be used to check the balance against. This token must be valid, to generate a new one:

Run:

```bash
passmarked connect
```

or head over to:

```bash
https://passmarked.com/grant
```

The following parameters must be passed:

* **token** - The token used to authenticate with the API
* **uid** - UID of the report to return

# Response

The response returned will contain the following:

* status = [ok/error] indicating whether the request was a success
* item = JSON object with the balance information

The "item" property returned will be the following:

```javascript
{
  "status":  "ok",
  "item":    {
    ... report with details ...
   }
}
```

## Samples

### CURL

```bash
curl https://api.passmarked.com/v2/reports/<uid>?token=<token>
```

### Terminal:

```bash
passmarked get <uid> [--format=json]
```

which will output something like:

```bash
Report UID
```

### NPM Module

```javascript
var passmarked = require('passmarked');

// create and run a report, waiting for it to finish
passmarked.get({
  
  token: "<token>",
  uid:   "<uid-of-report">
  
}, function(err, balance) {

  console.error(err);
  console.dir(balance);

});
```