[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Card Quote

<img width="1038" alt="Screenshot 2025-02-18 at 10 28 35 AM" src="https://github.com/user-attachments/assets/743ed333-227b-4c9d-8897-fbe100cd5d89" />


## Overview

Displays a quotation and citation in a box for emphasizing an important point.

| field | description                                                                                | required |
| ----- | ------------------------------------------------------------------------------------------ | -------- |
| bg    | optional value of "dark" to display a dark background color otherwise will display as gold | no       |
| cite  | optional string to display a citation                                                      | no       |
| text  | required text for displaying a quote                                                       | yes      |





## Examples

### As a link

```
{{< quote-block bg="dark" text="The big idea goes here" cite="Dr. Meredith Larson, Department of Education" >}}
```


<details>
<summary>Example</summary>
<img width="1038" alt="Screenshot 2025-02-18 at 10 28 35 AM" src="https://github.com/user-attachments/assets/743ed333-227b-4c9d-8897-fbe100cd5d89" />
</details>

Live page: [Understanding the Digital Analytics Program](https://digital.gov/guides/dap/).


