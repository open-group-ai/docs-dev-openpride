# Public sitemap coverage

[Implementation](https://github.com/open-group-ai/openpride/pull/344) and [release](https://github.com/open-group-ai/openpride/pull/345) complete QA-20261209-OP-WEB-009. The sitemap now includes the public cities, places, organizations, support, concierge and capture pages. The API typecheck and an isolated database test passed.

CI 49183382278 supplied the API. The release reused the previous web assets. Verified SHA-256 `d2d0a873d33504de326581bdac9008a28eeec0e452c982fa988f7506767676c6`, backup 20261214001402, readiness and both services. Production revision 587b1b0ee2f0 returned 17 sitemap entries with each new route once, no private paths and no query strings or fragments. HEAD and GET both returned 200. Both responses restrict microphone access to the same origin, deny camera and geolocation, and omit Google Fonts from CSP.
