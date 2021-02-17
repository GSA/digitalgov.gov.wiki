Archiving News posts
* Remove any references to the post in any other content
    * Search for the post slug to find these references. They will look like: `{{< ref "2015-03-12-the-new-fedramp-gov-is-here.md" >}}`
    * If these references don’t get removed, the Hugo build will fail
* Add an `expirydate` in the post front matter. Ex. `expirydate: "2020-09-02"`
* Add an alias to [redirect the page](https://github.com/GSA/digitalgov.gov/wiki/Redirects) to another piece of content if needed

See this [PR](https://github.com/GSA/digitalgov.gov/pull/3258/files) as an example.

*Note: this only seems to work for News content items, need to investigate how to best archive other pieces of content