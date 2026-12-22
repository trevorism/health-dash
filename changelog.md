## 0.5.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

Upgrade datastore-client to 4.2.1.

## 0.4.0

Move the session onto the shared auth libraries. The dashboard now follows the
session rather than the page load, so signing in starts it without a reload, and
the signed out page offers a sign in button.

## 0.3.0

Make tables sortable.

## 0.2.0

Add a loading indicator and updated dependencies.

## 0.1.0

Initial release