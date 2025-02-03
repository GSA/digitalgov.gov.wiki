[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Note
The Note Short code is intended to help contributors apply call-outs and highlight important information quickly and easily.

## Overview


`background-color` uses color from [USWDS System tokens](https://designsystem.digital.gov/design-tokens/color/system-tokens/).
`icon` uses [USWDS icon component](https://designsystem.digital.gov/components/icon/) name.

| note variant | icon          | backround-color | guidance | live page                                                                                     |
| ------------ | ------------- | --------------- | -------- | --------------------------------------------------------------------------------------------- |
| default      | notifications | `blue-5`        |          | [link](https://digital.gov/2020/01/30/adopting-uswds-one-step-at-time/)                       |
| activity     | assessment    | `orange-warm-5` |          | [link](https://digital.gov/2020/01/30/adopting-uswds-one-step-at-time#1-start-by-understanding-and-integrating-the-principles)                        |
| action       | campaign      |                 |          | [link](https://digital.gov/2022/10/24/managing-stakeholder-feedback-lessons-from-experience/) |
| alert        | report        | `red-5`         |          | [link](https://digital.gov/guides/hcd/design-concepts/up-next/#content-start)                 |
| comment      | comment       | `blue-cool-10`  |          | n/a                                                                                           |
| video        | fast_forward  |                 |          | n/a                                                                                           |
| join         | groups        |                 |          | [link](https://digital.gov/communities/community-guidelines/)                                 |
| disclaimer   | info          | `gray-cool-3`   |          |                                                                                               |



## Guidance

> [!NOTE]
> Need to provide usage descriptions for each component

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

Live page: [Adopting the USWDS, One Step at a Time](https://digital.gov/2020/01/30/adopting-uswds-one-step-at-time/).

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

Live page: [Adopting the USWDS, One Step at a Time](https://digital.gov/2020/01/30/adopting-uswds-one-step-at-time#1-start-by-understanding-and-integrating-the-principles).

#### Usage

Used to emphasize call outs for content.


