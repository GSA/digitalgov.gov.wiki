[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Box
A box is simpler version of the note component.
It only has background color and text content.

## Overview

The box short code takes several color options


| option       |
| ------------ |
| `base`       |
| `base-light` |
| `base-dark`  |
| `light-gray` |


## Variants

### Default
<img width="568" alt="Screenshot 2025-01-29 at 10 26 11 AM" src="https://github.com/user-attachments/assets/e6ffe658-9bc8-4a16-b2a7-79720a653350" />


### Base
<img width="576" alt="Screenshot 2025-01-29 at 10 24 25 AM" src="https://github.com/user-attachments/assets/777547a4-55f9-4c63-b086-7f95359e4951" />

### Base Light
<img width="573" alt="Screenshot 2025-01-29 at 10 22 06 AM" src="https://github.com/user-attachments/assets/0a28bb6b-33b0-4c5c-8ee6-ce5cdbe8fc9b" />

### Base Dark
<img width="572" alt="Screenshot 2025-01-29 at 10 25 15 AM" src="https://github.com/user-attachments/assets/5d8daacd-1936-4a92-998c-82b590d6c950" />


## Guidance

> [!NOTE]
> Need more info on when to use over the note

## Examples

### Box

Markdown can be used within the box short code.

```
{{< box >}}**What is a minimum viable product?**

A minimum viable product, or MVP, is a product with enough features to attract early-adopter customers and validate a product idea early in the product development lifecycle.
{{< /box >}}
```

<details>
<summary>Example</summary>
<img width="578" alt="Screenshot 2025-01-29 at 10 29 31 AM" src="https://github.com/user-attachments/assets/729a1fa2-9991-4e2b-915b-137d7e83910d" />

</details>

Live page: [Navigating digital acquisitions](https://digital.gov/2024/11/26/navigating-digital-acquisitions/) and [A five-step plan for communicating with leadership](https://digital.gov/2024/05/20/a-five-step-plan-for-communicating-with-leadership/).

#### Usage

???


### Box Variants

Use the `color` value to display a different background color.

> [!WARNING]
> This is not used in the codebase

```
{{< box color="base-light" >}}

1. Read over the design principles with your team.
2. Note which ones resonate most with your team and why.
3. List the decisions you’ve recently made, and actions you and your team are - already doing that fall under one or more of the design principles.

{{< /box >}}
```

#### Usage




