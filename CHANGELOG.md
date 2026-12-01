# hsm-adapter

## 0.2.0

### Minor Changes

- c80b6b9: Breaking: `AuthoriseTransactionResponse` returns the FSP's decision as an `AuthorisationResult` enum in the new `result` field instead of an Authorization Response Code. The `arc` field is removed and its number reserved. The caller now maps the result to an Authorization Response Code (EMV tag 8A). The ARPC is generated on approval only.
