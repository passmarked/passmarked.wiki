[Passmarked](http://passmarked.com) sends realtime information about the current page/site being checked this allows dashboards to be shown in realtime while testing pages and entire websites.

# Subscribe

To subscribe a key must be given to the websocket server with the reportuid.

For example to subscribe to report uid **123123123** the key **report.123123123** must be sent to the websocket server.

The following is expected:

```json
{ "key": "report.123123123" }
```

# Unsubscribe

To unsubscribe from a key without closing the connection, the following can be sent:

```json
{ "action": "remove", "key": "report.123123123" }
```

# Listen to all recursive reports for a website

When new reports are run the current connection will not pick up the new report sessions, each website has a secret which can be used to listen for data:

```json
{ "key": "website.<secret>" }
```

Which will provide only the **session** event to notify users of new reports that are running and provide navigation to them.

# Events per Type

Depending on the type of report the events will vary to not clog up the pipes:

## Recursive

Recursive reports check a entire website and will receive the following events:

* **session** - Updates to the current session that contains information about our current crawl through a website, this is mainly overview stats such as counters.
* **page** - Information when a page is found and finished running.
* **issue** - Information about a new issue that came up during the session
* **occurrence** - Information about occurrence that was found with code blocks and detailed information on the location that a rule marked.

## Single Page

Single page reports check only a single page and differ a bit on the information that will be sent:

* **page** - Information about the page itself including current status and stats such as page size as it is parsed.
* **issue** - Information about any rules that have been broken.
* **occurrence** - Information about occurrence that was found with code blocks and detailed information on the location that a rule marked.

# Events

## Session

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```javascript
{
  "event":      "session",
  "uid":        "<uid-of-session>",
  "item":       {
    
      /**
      * UID of the page
      **/
      "uid": "<UID-HERE>",
      /**
      * Current status of the report
      **/
      "status": "busy|paused|done",
      /**
      * Result of the crawl
      **/
      "result": "error|credits|success",
      /**
      * Number of pages found so far till "status" is "done"
      **/
      "pendingPages": 123,,
      /**
      * Number of pages processed so far till "status" is "done"
      **/
      "finishedPages": 123,
      /**
      * Score of recursive report, this score
      * will keep updating till "status" is marked
      * as "done".
      **/
      "score": 80,
      /**
      * Amount downloaded through the entire session in bytes.
      **/
     "download": 123123,
      /**
      * Average size of a page in the session
      **/
     "size": 123123,
      /**
      * Biggest page found in bytes
      **/
     "biggest": 123123,
      /**
      * Smallest page in bytes
      **/
     "smallest": 123123,
      /**
      * Average loadtime for all the pages in ms
      **/
     "loadtime": 123123,
      /**
      * Page with the lowest loadtime found in ms
      **/
     "fastest": 123123,
      /**
      * Page with the most amount of loadtime in ms
      **/
     "slowest": 123123,
      /**
      * Average requests per page
      **/
     "requests": 123,
      /**
      * Average requests per page
      **/
     "avgrequests": 123,
      /**
      * Total number of occurrences of issues found
      **/
     "count": 4,
      /**
      * Count of critical found
      **/
     "criticals": 1,
      /**
      * Count of errors found
      **/
     "errors": 1,
      /**
      * Count of warnings found
      **/
     "warnings": 1,
      /**
      * Count of notices found
      **/
     "notices": 1,
     /**
     * Array of summarised tests that took place
     **/
     "tests": [
     
       {
         "key": "network",
         "category": "performance",
         "count": 4,
         "criticals": 1,
         "errors": 1,
         "warnings": 1,
         "notices": 1,
       }
     
     ]

  }
}
```

## Page

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```javascript
{
  "event":      "session",
  "uid":        "<uid-of-[session|page]>",
  "item":       {
    
      /**
      * UID of the page
      **/
      "uid": "<UID-HERE>",
      /**
      * Current status of the report will only be 
      * sent on done for recursive reports
      **/
      "status": "pending|running|testing|done",
      /**
      * Result of the crawl
      **/
      "result": "success|origin|timeout|notfound|auth|invalid|failed|expired",
      /**
      * Score of recursive report, this score
      * will keep updating till "status" is marked
      * as "done".
      **/
      "score": 80,
      /**
      * Size of page
      **/
     "size": 123123,
      /**
      * Loadtime in ms
      **/
     "loadtime": 123123,
      /**
      * Requests to render page
      **/
     "requests": 123,
      /**
      * Total number of occurrences of issues found
      **/
     "count": 4,
      /**
      * Count of critical found
      **/
     "criticals": 1,
      /**
      * Count of errors found
      **/
     "errors": 1,
      /**
      * Count of warnings found
      **/
     "warnings": 1,
      /**
      * Count of notices found
      **/
     "notices": 1,
     /**
     * Array of summarised tests that took place
     **/
     "tests": [
     
       {
         "key": "network",
         "category": "performance",
         "count": 4,
         "criticals": 1,
         "errors": 1,
         "warnings": 1,
         "notices": 1,
         "score": 70.1
       }
     
     ]

  }
}
```

## Test

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```javascript
{
  "event":      "test",
  "uid":        "<uid-of-[session|page]>",
  "item":       {
    
    "key": "network",
    "category": "performance",
    "count": 4,
    "criticals": 1,
    "errors": 1,
    "warnings": 1,
    "notices": 1
    
  }  
}
```

## Issues

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```javascript
{
  "event":      "issue",
  "uid":        "<uid-of-session>",
  "websiteid":  "<id-of-registered-website>",
  "item":       {
    
      /**
      * User friendly message of issue here
      **/
      "message": "User friendly message here",
      /**
      * Type
      **/
      "type": "notice|warning|error|critical",
      /**
      * Spotlight information for important issues
      **/
      "spotlight": "User friendly message here",
      /**
      * Number of pages this happens occurs on
      **/
     "pages": 4,
      /**
      * Impact of the rule out of a 100, 100 being very bad
      **/
     "weight": 4,
      /**
      * Total number of occurrences of issues found
      **/
     "count": 4,
      /**
      * Count of critical found
      **/
     "criticals": 1,
      /**
      * Count of errors found
      **/
     "errors": 1,
      /**
      * Count of warnings found
      **/
     "warnings": 1,
      /**
      * Count of notices found
      **/
     "notices": 1

  }
}
```

## Occurrences

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```javascript
{
  "event":      "occurrence",
  "uid":        "<uid-of-session>",
  "item" : {
  
    message:     "Information $ the data $ like $",
    uid:         "<uid-of-rule>",
    test:        "network",
    file:        "<url-of-file-this-was-found>",
    category:    "performance",
    page:        "<uid-of-page>",
    url:         "<url-of-page>",
    display:     "<url|code>", // sets how to show the occurrence
    identifiers: [ "about", "found", "<html>" ],
    tools:       [ 'urlopener' ],
    code:        {
      "start":   100,
      "suject":  102,
      "end":     103,
      "text":   [
    
        "<html>",
        "  <head>",
        "    <title>test</title",
        "    <meta name="description" content="">"
        
      ]
    }

  }
}
```