# Mobile navigation spacing

[Implementation](https://github.com/open-group-ai/openpride/pull/351) and [release](https://github.com/open-group-ai/openpride/pull/352) address QA-20261209-OP-LP-003. Below 440px the community and personal tabs get more space. All tabs allow larger text to wrap within padded bounds. Web typecheck and 90 width calculations passed with the bundled semibold font across three languages and six widths.

Verified CI 49185136551, release SHA-256 `37229b77dfbde17dcd90a10dcaf332c14c63147657e3ab184928b8383ec4a40a`, navigation CSS, short prompts, disabled headline hyphenation, backup 20261214002951, readiness, both services and public revision d681d178c55a. Independent visual confirmation at 320px and 390px with normal and enlarged text remains outstanding.
