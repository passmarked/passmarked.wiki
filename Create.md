Reports can be run, in realtime, on the [Passmarked](http://passmarked.com) platform. These reports can be run through the CLI client or by talking to the [Passmarked API](https://api.passmarked.com).

* [Parameters](#parameters)
* [Realtime Updates](#parameters)
* [Starting a single page report](#quick) from the [API](#quick), [Terminal](#quick) or [NPM Module](#quick)
* [Starting a recursive report over a site](#quick) from the [API](#quick), [Terminal](#quick) or [NPM Module](#quick)

# Parameters

The `passmarked.create` takes a few parameters which can be used to control what is run and how:

* **url** - Is required and must point to the fully qualified URL of the page/website to be tested. In a single page report this will be treated as the target for the system. If the report will be recursive, the url specified both the registered website to use and the starting location of the crawl. Crawls that have filters such a custom starting point will not be shown on the live dashboard.
* **token** - The token to authenticate with the [Passmarked](http://passmarked.com) API.
* **recursive** - Boolean, if true the registered website will be used and a crawl started.
* **limit** - The number of pages to limit a recursive run for testing smaller batches. Expects a 32bit integer, anything lower than 1 will be treated as "no limit".
* **bail** - If specified the system will stop crawling once it hits the specified level of issue found.
* **level** - The level of the issue on which to bail, only required when **--bail** is requested.
* **patterns** - A array of regex patterns that the crawler will use to check if a web page should be crawled.

## Realtime / Websockets

When running a single page report or a website-wide report, websockets are created for realtime updates. These websockets are connected to `ws://passmarked.com`, which provides live data.

We can't see a big problem with firewalls in this case, but thought it worth noting for the developer documentation.

## Quick samples.

### Single Page

#### CURL: [testing] ###

```bash
curl -X POST --data "url=<url>&token=<token>" https://api.passmarked.com/v1/reports
```

> Note using the API directly means to receive realtime results the client will need to register over WebSockets or perform polling with `https://api.passmarked.com/v1/reports/<report-uid>` (Adding `?min=true` will return a summarised version for faster responses).

#### PASSMARKED CLI:

```bash
passmarked io.co.za
```

#### NPM Module

```javascript
var passmarked = require('passmarked');

// create and run a report, waiting for it to finish
var report = passmarked.createReport({

  url:     'http://example.com',
  token:   '<token>'

});
report.on('done', function(err, data) {

  var result = this.getResult();
  console.log('done with a score of ' + result.getScore());
  console.dir(result.toJSON());

});
report.on('update', function() {

  var result = this.getResult();
  console.log(result.countPendingTests() + "/" + result.countTests());

});
report.start(function(err) {

  if(err) {

    console.log('Something went wrong starting the report');
    console.error(err);

  } else {

    console.log('Report started');

  }

});
```

which will run a single page with full details to use. Full websites can also be crawled directly from code by running a "recursive" report:

```javascript
// create and run a report, waiting for it to finish
var report = passmarked.createReport({

  url:         'http://example.com',
  token:       '<token>',
  recursive:   true,
  limit:       50,
  bail:        true,
  patterns:    [  ]

});
report.on('done', function(err) {

  var result = this.getResult();
  console.log('done with a score of ' + result.getScore() + ' after going through ' + result.countPages() + ' pages');
  console.dir(result.toJSON());

});
report.on('page', function(err, page) {

  console.log('Processed page - ' + page.getURL() + ' score ' + page.getScore());

});
report.on('update', function(err) {

  var result = this.getResult();
  console.log('pages ' + result.countProcessedPages() + '/' + result.countPages());

});
report.start(function(err, crawl) {

  if(err) {

    console.log('problem starting the recursive report');
    console.error(err);

  } else {

    console.log('crawl started');

  }

});

```