[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Asset Static

Creates a link to a static file (PDF, PowerPoint, Word Document, etc...).

## Overview


| field  | description                                    |
| ------ | ---------------------------------------------- |
| label  | Text to display for the link                   |
| file   | The name of the file stored on the s3 bucket   |
| button | Displays a button for the link instead of text |



## Examples

### As a link

```
{{< asset-static file="Slides-Methods1-Byrd-Raising-Design-Voice.pdf" label="View the slides (PDF, 5.95 MB, 52 pages)" >}}
```


<details>
<summary>Example</summary>
<img width="693" alt="Screenshot 2025-02-10 at 2 14 04 PM" src="https://github.com/user-attachments/assets/50915b15-ecb5-46e7-aca9-2a527abd4ee4" />
</details>

Live page: [Government UX Summit 2019](https://digital.gov/event/2019/05/15/2019-government-ux-summit/).


### As a button

```
{{< asset-static button file="Slides-Methods1-Byrd-Raising-Design-Voice.pdf" label="View the slides (PDF, 5.95 MB, 52 pages)" >}}
```


<details>
<summary>Example</summary>
<img width="1062" alt="Screenshot 2025-02-10 at 2 23 34 PM" src="https://github.com/user-attachments/assets/e63b99fc-d1e3-45c5-87fd-0e4dd18ba854" />

</details>

Live page: [Internal Controls Addendum](https://digital.gov/guides/rpa/rpa-playbook-internal-controls/).
