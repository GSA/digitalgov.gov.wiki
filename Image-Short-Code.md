[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Images
Images are stored on an S3 bucket and uses a URL lookup pattern that pulls from a yaml file to get the name of the image.

## Overview
Not all images have shortcodes in Hugo so they cannot be used in content pages.

| name             | description                                                  | shortcode |
| ---------------- | ------------------------------------------------------------ | --------- |
| img              | used on content pages                                        | yes       |
| img-right        | used on content pages for justified right placement          | yes       |
| img-featured     | used on card-news.html and card-stream.html, not a shortcode | no        |
| img-flexible     | used on guides content pages                                 | yes       |
| legacy-img       | used in content from 2012-2019, do not use                   | yes       |
| legacy-img-right | used in content from 2012-2019, do not use                   | yes       |
| img-bw           | not used                                                     | no        |



## Guidance

Most of the time you'll be using `img` and `img-right` short codes for content pages.
Using the `align` and `inline` fields for the `img` short code gives the most flexibility for displaying images within content.

> [!NOTE]
> `img-right` can be replaced with `img align="right"` in most cases


**img**

| field  | values               | function                                                                          |
| ------ | -------------------- | --------------------------------------------------------------------------------- |
| src    | "image-name"         | the name of the image, can be found in the yaml file as the uid field             |
| alt    | "alt text goes here" | alt text for accessibility and screen readers                                     |
| align  | left, center, right  | set the horizontal alignment for an image                                         |
| inline | true                 | to get two images paired next to each other, use align="center" and inline="true" |


**img-right**

| field  | values               | function                                                                          |
| ------ | -------------------- | --------------------------------------------------------------------------------- |
| src    | "image-name"         | the name of the image, can be found in the yaml file as the uid field             |
| alt    | "alt text goes here" | alt text for accessibility and screen readers                                     |



## Examples

### Basic Image

Simplest use of adding an image to content. This will add the image as a "paragraph" taking up the entire width of the page.

```
{{< img src="UID" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="1032" alt="SCR-20250122-irvo-2" src="https://github.com/user-attachments/assets/dd561bfc-b586-4921-87b6-efba987d9523" />
</details>

Live page: [Data.gov launches metrics tools](https://digital.gov/2024/09/13/datagov-launches-metrics-tools/).


#### Usage

- creates a new block in the content flow for the image

### Align Right

Justifying an image to the right will allow text to wrap around the image.

```
{{< img src="UID" align="right" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="808" alt="SCR-20250122-iytl-2" src="https://github.com/user-attachments/assets/b5ecfb66-7ddf-47a1-b74e-175a01d0bf40" />
</details>

Live page: [Building a culture of customer experience across government](https://digital.gov/2024/10/07/building-a-culture-of-customer-experience-across-government/).


#### Use Cases

- author pics
- smaller images that compliment a block of content

### Align Left


Justifying an image to the left will allow text to wrap around the image.

```
{{< img src="UID" align="left" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="831" alt="SCR-20250122-izjy-2" src="https://github.com/user-attachments/assets/d60f00b7-af19-404f-8929-fe3df850c79f" />
</details>

Live page: [Shedding Light on Underserved Users through Research](https://digital.gov/2017/08/17/shedding-light-on-underserved-users-through-research/).



#### Use Cases

- author pics
- smaller images that compliment a block of content

### Align Center

Setting `align="center"` with `inline="true"` will allow two images to sit right next to each other.


```
{{< img src="UID" align="center" inline="true" alt="ALT_TEXT" >}}
{{< img src="UID" align="center" inline="true" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="860" alt="SCR-20250122-jarx-2" src="https://github.com/user-attachments/assets/31a0fc6b-fa18-4363-a773-aef043f35451" />
</details>

Live page: [Determining the true value of a website: A GSA case study](https://digital.gov/2024/04/16/determining-the-true-value-of-a-website-a-gsa-case-study/).


#### Use Cases

- pairs related images on same line

### Image Right

> [!WARNING]
> The same functionality can be achieved with the `img` short code above

```
{{< img-right src="UID" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="779" alt="SCR-20250122-iumw-2" src="https://github.com/user-attachments/assets/dae30ec9-de06-48c1-a9a1-53e5b60b5e68" />

</details>

Live page: [Spring 2024 Community Summit](https://digital.gov/event/2024/03/13/spring-2024-community-summit/).

#### Use Cases

Use for images that need to be aligned to the right of content.

- author images
- agency logos


### Image Flexible

Used mostly on the guides content pages. Provides a `small` option that will use the `600px` sized version instead of the full sized image to fit within the content.

```
{{< img-flexible src="UID" small="true">}}
```

<details>
<summary>Example</summary>
![SCR-20250122-jetl-2](https://github.com/user-attachments/assets/5f5c9387-73a9-435c-b0cc-5ab823281360)
</details>

Live page: [Design concepts guide: designed things](https://digital.gov/guides/hcd/design-concepts/designed-things/#content-start).

#### Use Cases

Useful for selecting normal image size or smaller `600px` version depending on content needs.

- guide content pages

