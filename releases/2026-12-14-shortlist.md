# Discovery dates and shortlist criteria

[Implementation](https://github.com/open-group-ai/openpride/pull/341) and [release](https://github.com/open-group-ai/openpride/pull/342) address QA-20261209-OP-WEB-007. The web date controls stack when there is too little space for both. Each shortlist criterion uses its own translated confirmation or warning badge. Uncertain criteria retain the reason. Matching, storage and API behaviour are unchanged.

Web typecheck, 19 isolated database tests, six criterion renders and three timezone checks passed. CI 49182606394 supplied the web assets. Verified the packaged styles, labels, price exclusions and compare limit, reuse of the prior API, backup 20261214000641, readiness, both services and public revision 446c44fe4e02. Release SHA-256 was `618f068343ca357a202729d8916e758cf6df9254ea3be06c5a429d7f9c3d1833`. Independent visual confirmation of the narrow date controls and status labels remains open.
