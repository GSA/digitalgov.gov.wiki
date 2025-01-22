# Images


## Description
Images are stored on an S3 bucket and uses a URL lookup pattern that pulls from a yaml file to get the name of the image.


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

Simplest use of adding an image to content.

```
{{< img src="UID" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="1032" alt="SCR-20250122-irvo-2" src="https://github.com/user-attachments/assets/dd561bfc-b586-4921-87b6-efba987d9523" />
</details>

See [live page](https://digital.gov/2024/09/13/datagov-launches-metrics-tools/).

#### Usage

Covers most cases.


### Image Right


```
{{< img-right src="UID" alt="ALT_TEXT" >}}
```

<details>
<summary>Example</summary>
<img width="779" alt="SCR-20250122-iumw-2" src="https://github.com/user-attachments/assets/dae30ec9-de06-48c1-a9a1-53e5b60b5e68" />

</details>

See [live page](https://digital.gov/event/2024/03/13/spring-2024-community-summit/).

#### Use Cases

Use for images that need to be aligned to the right of content.

- author images
- agency logos
