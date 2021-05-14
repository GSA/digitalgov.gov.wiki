Digital.gov has 2 content types in the news feed:

1. [Short link posts](#short-link-posts)
1. [Regular, full blog posts](#full-blog-posts)

### Short link posts  
Are used to highlight content from another source without directly re-posting the content. We use this in a few ways.
1. To link to content outside of digital.gov. This could be an article, video, social media, or really anything with a URL. 
1. To link to content digital.gov has recently published or updated elsewhere on the site i.e. and new Resource page to display it on the home page feed.  

These should only be links to federal government sources to eliminate any conflict with promoting outside sources.

An example short link post:
<img width="1060" alt="Screen Shot 2020-10-13 at 11 05 58 AM" src="https://user-images.githubusercontent.com/2197515/95879243-21be7800-0d44-11eb-838e-e12961dfc627.png">

For short link posts, a [Source](https://github.com/GSA/digitalgov.gov/wiki/Sources-on-Digital.gov) is required to reference the original content producer. Be sure to check that the appropriate Source has already been added to the digital.gov Sources list, if not, you'll need to create it first. Follow the instructions in the [Source wiki page](https://github.com/GSA/digitalgov.gov/wiki/Sources-on-Digital.gov).

Here is an [example short link post](https://raw.githubusercontent.com/GSA/digitalgov.gov/main/content/news/2021/04/2021-04-01-building-a-user-centered-data-strategy.md). 

**NOTE** the special formatting that is added to the `deck` and `summary` fields to distinguish the title text. 

### Full blog posts  
Are generally used as content marketing to post original content which leads the reader to raise awareness of a program, resource, service, or topic. These are used for case studies or content that may change and no longer be relevant in a few years like technology updates.

**Blog post fields:**


Kicker -
The kicker is the short descriptive text displayed above the title. Ex. "DAP LEARNING SERIES, 10X, OR VIDEO (the default once a youtube_id is added).

Deck - 
* Subtitle on the actual post
* Doesn’t usually have punctuation

Summary - 
* Shows on the list page and on social media posts
* Should have punctuation
* Is usually a sentence

Primary images
* Shows on social media cards


Topics -
This field is a select list which allows you to pick topics from the ones available on the platform. Start typing in the topic and then choose from the list of items displayed to you. Do not enter a new topic here, only choose from the ones available. You can see the full list of current platform topics on the [digital.gov topics page](https://digital.gov/topics/) and learn more about [topics in the wiki](https://github.com/GSA/digitalgov.gov/wiki/Content-type---Topics). A good practice is to look at a previous event that is similar and choose the same topics as that event.

The topics that you choose here are used to populate the Event sidebar. If the sidebar area is blank, that means you need to go in and add topics to the event. Topics are also used to populate the Upcoming and Past events in the Community of Practice individual pages.

If the topics don't pre-populate (shows No results found) when you start typing then it is likely that the topics API is broken and needs to be repaired. See the [APIs wiki page](https://github.com/GSA/digitalgov.gov/wiki/APIs) for how to fix.

Weight -

In general, weight determines the visibility of the page on the platform. This behaves differently for each content type.
For events, adding a weight isn't needed. Events will display without a weight of 1. In fact, adding a weight of 1 to the events will actually cause some unwanted side effects where the event will appear at the end of the upcoming list instead of correct chronological order on the Events page.
For news, adding a weight isn't needed. News posts will display without a weight. Adding a weight of 1 to the new post will make it "sticky" on the home page. Meaning it will display above any other posts with no weight.