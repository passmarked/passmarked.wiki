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
* items = List of websites registered to the token

The "item" property returned will be the following:

```javascript
{
  id: 113,
  label: "example.com",
  secret: "<secret of website>",
  domain: "example.com",
  status: "available",
  created: "2016-06-07T13:13:39.719Z",
  lastupdated: "2016-07-06T11:46:56.065Z",
  history: [
    /** list of recent 5 recursive sessions **/
    {
      issues:    9,
      pages:     1,
      score:     78.42,
      uid:       "<uid of the recursive report>",
      timestamp: "2016-07-05T15:00:02.064Z"
    }
  ],
  schedule: null,
  crawl: {
    uid: "2016073244c4ab026R",
    pages: 1,
    result: 10,
    notices: 2,
    warnings: 6,
    errors: 1,
    criticals: 0,
    count: 9
  }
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