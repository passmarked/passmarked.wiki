[Passmarked](http://passmarked.com) sends realtime information about the current page/site being checked this allows dashboards to shown in realtime while testing pages and entire websites.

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

# Recursive Reports

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```
{
  "event": "session"
}
```

# Single Page Reports

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```
{
  "event": "page"
}
```

# Tests running on the platform

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```
{
  "event": "page"
}
```

# Issues

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```
{
  "event": "page"
}
```

# Occurrences

Reports that run across a entire website emits the following event for any updates on the global stats while checking the site.

```
{
  "event": "page"
}
```