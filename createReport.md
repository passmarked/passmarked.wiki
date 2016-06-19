Reports can be run, in realtime, on the [Passmarked](http://passmarked.com) platform. These reports can be run through the CLI client but also directly from code as such:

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