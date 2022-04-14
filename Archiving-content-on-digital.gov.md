### Archiving News posts
The editorial team will be responsible for this process. When it is determined a page, article, or event has significantly outdated information that is not worth updating, the page will be set to expired.
Before setting the page to expired, an internal link check must be performed, to see what other digital.gov pages are linking to it (so we don’t create broken links).

* Add the page to the Internet Archive Wayback Machine, https://web.archive.org 
* Remove any references to the post in any other content
    * Use Atom (or similar) to search your local copy of the website for the post slug to find these references. They will look like: `{{< ref "2015-03-12-the-new-fedramp-gov-is-here.md" >}}`
    * If these references don’t get removed, the Hugo build will fail
* Add an `expirydate` in the post front matter. Ex. `expirydate: "2020-09-15"` (year-month-day)
* If needed, add an alias to [redirect the page](https://github.com/GSA/digitalgov.gov/wiki/Redirects) to another piece of content

See this [PR](https://github.com/GSA/digitalgov.gov/pull/3258/files) as an example.

*Note: this only seems to work for News content items, need to investigate how to best archive other pieces of content

Pages that are automatically generated, like `topic` or `author` lists, do not need any action taken. When the page is archived, it will no longer show on these auto-generated lists.