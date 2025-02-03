[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Youtube
Embeds a youtube player in page content.

## Overview

There are two ways to display a youtube player: a short code used on content pages or on an event page that uses two front matter fields.


| field/short code | description                                                 | function                             |
| ---------------- | ----------------------------------------------------------- | ------------------------------------ |
| youtube_id       | frontmatter field that takes a youtube id                   | front matter field for an event page |
| youtube_title    | front matter field that displays a title for screen readers | front matter field for an event page |
| youtube          | short code component                                        | short code for content pages         |



## Guidance


**youtube short code**


| field      | description                                     | required |
| ---------- | ----------------------------------------------- | -------- |
| id         | youtube video id                                | yes      |
| title      | title that will be displayed for screen readers | yes      |
| start_time | starting time position in seconds               | optional |



## Examples


### Basic Youtube Player

```
{{< youtube id="LE6F_X91UF8" title="Inclusive civic design: Engaging diverse communities to improve the early career experience" >}}
```

<details>
<summary>Example</summary>
<img width="791" alt="Screenshot 2025-01-29 at 9 22 47 AM" src="https://github.com/user-attachments/assets/01a58335-475f-46e3-8caa-fac340b5aae6" />
</details>

Live page: [2023 Government UX Summit](https://digital.gov/event/2023/06/14/2023-government-ux-summit/).

#### Usage

Embeds a youtube player into the main content block, will not autoplay.



### Youtube Player with Start Time

To set an automatic start time when the user presses play, use the `start_time`.

```
{{< youtube id="5R-6WvAihms" title="Screen Reader Basics: VoiceOver" start_time="145" >}}
```

<details>
<summary>Example</summary>
<img width="809" alt="Screenshot 2025-01-29 at 9 27 12 AM" src="https://github.com/user-attachments/assets/7d045850-2e02-44e3-8497-494bf4b0aaa9" />
</details>

<details>
<summary>Getting the time for a video</summary>
Navigate to the time with the scrollbar and click share and check **start at**
<img width="1296" alt="Screenshot 2025-01-29 at 9 28 47 AM" src="https://github.com/user-attachments/assets/1c664633-4d82-46b2-826d-6c31275353d9" />
</details>

Live page; [Accessibility for teams](https://digital.gov/guides/accessibility-for-teams/front-end-development/).

#### Usage

Embeds a youtube player into the main content block with a certain start time.


### Event Page Youtube Player

Event pages provide two front matter fields to set the `id` and `title`. They are both set together.

- If not provided, then no video will display
- If provided, then youtube video will display at top of the page


```
youtube_id: 8zkHN3rxXHw
youtube_title: "Continuously improve your website by using customer feedback and web analytics: An IRS case study"
```

<details>
<summary>Example</summary>
<img width="758" alt="Screenshot 2025-01-29 at 9 35 03 AM" src="https://github.com/user-attachments/assets/149823fd-2c32-4c0b-9cfe-0211408df083" />
</details>

Live page: [Continuously improve your website by using customer feedback and web analytics: An IRS case study](https://digital.gov/event/2023/01/25/continuously-improve-your-website-by-using-customer-feedback-and-web-analytics-an-irs-case-study/).

#### Usage

Embeds a youtube player into the top of the page.

