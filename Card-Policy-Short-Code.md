[Back](https://github.com/GSA/digitalgov.gov/wiki/Short-Codes-&-Components)

# Card Policy

<img width="704" alt="Screenshot 2025-02-05 at 8 55 46 AM" src="https://github.com/user-attachments/assets/cfade02c-df15-4960-9f0a-65dc56711719" />

## Overview

Card policy is an accordion but used specifically for displaying legal copy for a policy or law.


## Guidance

Same as an accordion, show related content but without breaking the flow of the main content.


| field  | description                                                                                                          | required |
| ------ | -------------------------------------------------------------------------------------------------------------------- | -------- |
| title  | header for the card-policy                                                                                             | yes      |
| kicker | A short sub-title, options include: Law or Policy                                                                                                       | no       |
| src   | A link to the legislation | no       |



## Examples

### Statute/Memo

```
{{< card-policy src="https://www.congress.gov/111/plaws/publ274/PLAW-111publ274.pdf" kicker="Law" title="Plain Writing Act of 2010 (P.L. 111-274)" >}}

To enhance citizen access to Government information and services by establishing that Government documents issued to the public must be written clearly, and for other purposes.

_Be it enacted by the Senate and House of Representatives of the United States of America in Congress assembled,_

**SECTION 1. SHORT TITLE.**

This Act may be cited as the "Plain Writing Act of 2010".

**SECTION 2. PURPOSE.**

The purpose of this Act is to improve the effectiveness and accountability of Federal agencies to the public by promoting clear Government communication that the public can understand and use.
```


<details>
<summary>Example</summary>
<img width="337" alt="Screenshot 2025-02-05 at 9 11 43 AM" src="https://github.com/user-attachments/assets/64f5b293-b9ee-4357-a441-b7ee6756bd73" />

</details>

Live page: [An introduction to plain language](https://digital.gov/resources/an-introduction-to-plain-language/).
