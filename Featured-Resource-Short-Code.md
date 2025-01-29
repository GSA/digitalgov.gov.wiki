# Featured Resource
A rounded box that displays a guide kicker, title, summary, and image and links to an internal or external resource.

## Overview

The `featured-resource` can be implemented as a shortcode `featured-resource` or as a front matter field `featured_resources` for a topic page.

It also support internal and external links.


| field   | description                                             | required                                                          |
| ------- | ------------------------------------------------------- | ----------------------------------------------------------------- |
| title   | sets the title for external links                       | required for external links, optional override for internal links |
| summary | the short description for the resource                  | required for external links, optional override for internal links |
| link    | internal or external link                               | both internal and external links                                  |
| kicker  | a short label or message at the top of the resource box | required for external links, optional override for internal links |



## Guidance


### Internal Links
When setting an internal link, we use a relative path like `/resources/techfar-hub-get-started` to point to a hugo file.
Internal links use native methods to lookup the `title`, `summary` and `kicker` fields.

> [!NOTE]
> You can override the `title`, `summary` and `kicker` fields if you want to customize the copy


**front matter in a topics page**
```
featured_resources:
  resources:
    - link: "/resources/techfar-hub-get-started"
```


**shortcode**

```
{{< featured-resource link="/guides/hcd/discovery-concepts" >}}
```


### External Links
When setting an internal link, we use a relative path like `/resources/techfar-hub-get-started` to point to a hugo file.
Internal links use native methods to lookup the `title`, `summary` and `kicker` fields.

> [!NOTE]
> You can override the `title`, `summary` and `kicker` fields if you want to customize the copy


**front matter in a topics page**
```
featured_resources:
  resources:
    - link: "/resources/techfar-hub-get-started"
```


**shortcode**

```
{{< featured-resource link="/guides/hcd/discovery-concepts" >}}
```



## Examples


### Basic Note

With proper formatting, you can add markdown stylings with the component.

```
{{< note >}}
Three important things that you should understand about adopting [USWDS](https://designsystem.digital.gov/):

- **You don’t need to adopt the design system all at once.** In fact, we encourage you to adopt the design system incrementally, and adapt it to meet your agency’s mission and user needs.
- **You don’t need to add any special code to your website to get started.** In fact, we encourage you to start with the principles and guidance.
- **You don’t need to do a full-scale site redesign to start incorporating USWDS code and components.** In fact, we encourage you to start with something smaller like color tokens or the gov banner.

{{< /note >}}
```

<details>
<summary>Example</summary>
<img width="608" alt="Screenshot 2025-01-29 at 9 54 31 AM" src="https://github.com/user-attachments/assets/f28e46f7-6bbb-43bf-b177-5a3ad599e494" />
</details>

See [live page](https://digital.gov/2020/01/30/adopting-uswds-one-step-at-time/).

#### Usage

Displays a note box component in content.


### Note Variants

Use the `note_variant` value to display a different icon and background color.

```
{{< note variant="activity" >}}

1. Read over the design principles with your team.
2. Note which ones resonate most with your team and why.
3. List the decisions you’ve recently made, and actions you and your team are - already doing that fall under one or more of the design principles.

{{< /note >}}
```

<details>
<summary>Example</summary>
<img width="608" alt="Screenshot 2025-01-29 at 9 54 31 AM" src="https://github.com/user-attachments/assets/f28e46f7-6bbb-43bf-b177-5a3ad599e494" />
</details>

See [live page](https://digital.gov/2020/01/30/adopting-uswds-one-step-at-time#1-start-by-understanding-and-integrating-the-principles).

#### Usage

Used to emphasize call outs for content.


