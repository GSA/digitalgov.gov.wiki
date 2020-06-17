
[Hugo's built-in shortcodes](https://gohugo.io/content-management/shortcodes/)

#### Images
`{{< img src="UID" alt="ALT_TEXT" >}}`
- example: `{{< img src="peace-corps-customer-satisfaction" alt="A bar graph showing User Satisfaction: Task Completion vs. Content Comprehension" >}}`

#### Images, Right Aligned
`{{< img-right src="UID" alt="ALT_TEXT" >}}`
- example: `{{< img-right src="peace-corps-customer-satisfaction" alt="A bar graph showing User Satisfaction: Task Completion vs. Content Comprehension" >}}`


#### Facebook video
`{{< fb-video "FULL_VIDEO_LINK" >}}`
- example: `{{< fb-video "https://www.facebook.com/nih.nccih/videos/1405263649496849/" >}}`

#### YouTube embed
`{{< youtube EMBED_STRING >}}`
- example: `{{< youtube iLD4Bu6I2I8 >}}`

#### Instagram
`{{< instagram PHOTO_ID HIDECAPTION* >}}`
- example: `{{< instagram BWNjjyYFxVx >}}`
- example with hidden caption: `{{< instagram BWNjjyYFxVx hidecaption >}}`

#### Tweet
- `{{< tweet TWEET_ID >}}`
- example: `{{< tweet 877500564405444608 >}}`

#### Internal link
- `{{< ref "DESTINATION" >}}`
- by filename: `{{< ref "communities.md" >}}`
- by anchor: `{{< ref "communities.md#social" >}}`
- by relative url: `{{< ref "author/nirmala-ramprasad" >}}`
  - This is useful if the linked file is a generated file (like an author page) with no `.md` file to reference

#### External link
_No shortcode required_

Use standard markdown: `[LINK_TEXT](LINK_URL)`

#### Legacy image
- `{{< legacy-img src="IMAGE_PATH" alt="ALT_TEXT" >}}`
- example: `{{< legacy-img src="/2015/09/600-x-147-howto-icons-left-text.jpg" alt="Icons from FCPCCS toolkit" >}}`

#### Legacy image right
- `{{< legacy-img-right src="IMAGE_PATH" alt="ALT_TEXT" >}}`
- `{{< legacy-img-right src="2016/07/250-x-444-FEMA-app-Heat-Advisory-pg-1-for-Washington-DC-area-July-25th-2016.jpg" alt="Screen capture of the FEMA app's Heat Advisory for the Washington, DC area on July 25, 2016." >}}`

#### Legacy file
- `{{< legacy-file "FILE_PATH" >}}`
- example: `{{< legacy-file "2014/07/metadata-in-drupal-epa.pdf" >}}`

#### Accordion
- `{{< accordion kicker="Last update" title="April 1, 2020" icon="fas fa-copy" >}}  
inner text of what you want to collapse
{{< /accordion >}}`
![accordion expanded](https://user-images.githubusercontent.com/2197515/79498084-c14db880-7ff6-11ea-8be2-c591867c18a0.png)

#### Button
- Ex. {{< button href="https://socialmobileregistry.digitalgov.gov/admin" text="Register and Manage Accounts" >}}

#### Note
Note Shortcode — the following are all the iterations of the "note" shortcode and how to use them.

Note —
`{{< note >}}`
`text goes here...`
`{{< /note >}}`

A note can also include a button:
`{{< note butoon-text="submit">}}`
`text goes here...`
`{{< /note >}}`


Activity —
`{{< note "activity" >}}`
`Activity text goes here...`
`{{< /note >}}`

Alert —
`{{< note "alert" >}}`
`Alert text goes here...`
`{{< /note >}}`

Comment —
`{{< note "alert" >}}`
`> Comment goes here as a blockquote`

`additional text goes here...`
`{{< /note >}}`

#### Card Quote
- Ex.
```{{< card-quote text="Individual commitment to a group effort—that is what makes a team work, a company work, a society work, a civilization work." cite="Vince Lombardi, National Football League (NFL) coach" >}}{{< card-quote text="Individual commitment to a group effort—that is what makes a team work, a company work, a society work, a civilization work." cite="Vince Lombardi, National Football League (NFL) coach" >}}```

#### Asset Image
`asset-image` shortcode
`{{< asset-img path="/img/digitalgov-logo-black.svg" alt="" width="220" >}}`
<img width="624" alt="Screen Shot 2020-06-17 at 2 40 12 PM" src="https://user-images.githubusercontent.com/2197515/84936590-7ad51280-b0a8-11ea-9057-89a5af2239f9.png">  
`asset-image` shortcode dark
`{{< asset-img path="/img/digitalgov-logo-white.png" alt="" width="220" bg="dark" >}}`
<img width="638" alt="Screen Shot 2020-06-17 at 2 42 05 PM" src="https://user-images.githubusercontent.com/2197515/84936764-c12a7180-b0a8-11ea-82cf-99164201b4e5.png">