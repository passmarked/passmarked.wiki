Running reports on [Passmarked](http://passmarked.com) generate a specific JSON structure that allows anyone to work with the structure. Reports on the v2 system always have the following structure:

```javascript
{
  uid: "<UID-OF-REPORT>",
  url: "http://example.com/",
  domain: "example.com",
  port: 80,
  status: "pending|running|testing|done",
  result: "success|timeout|origin|auth|notfound|invalid|failed|error",
  recursive: [true/false],
  score: <score-here>,
  size: 812420,
  loadtime: 3696,
  requests: 31,
  tests: [
    {
      category: "performance",
      key: "inspect",
      created: 1467811346977,
      status: "pending|active|done",
      started: 1467811348691,
      result: "pending|skipped|running|done",
      score: 24.88,
      count: 1,
      notices: 1,
      warnings: 0,
      errors: 0,
      criticals: 0,
      ended: 1467811350611,
      timing: {
        started: "<timestamp from epoch>",
        ended: "<timestamp from epoch>",
        queued: 22,
        running: 343
      }
    }
  ],
  stack: [
    "font-awesome",
    "google-font-api",
    "modernizr",
    "underscorejs",
    "jquery"
  ],
  notices: 1,
  warnings: 7,
  errors: 1,
  criticals: 0,
  count: 18
}
```