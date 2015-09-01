# OidcTokenManager
The OidcTokenManager is a JavaScript library intended to run in browsers and possibly Cordova style applications. It provides management functions for tokens returns from the OIDC protocol. It includes the OidcClient library for the protocol level work (so it is not needed to also include that additional library).

## Configuration

The OidcTokenManager constructor requires a settings object as a parameter. The settings has these properties:

* Required
 * client_id (string): The OIDC/OAuth2 client identifier.
 * redirect_uri (string): The OIDC/OAuth2 redirect URI.
 * 
* Optional
 * post_logout_redirect_uri (string): The OIDC/OAuth2 post-logout redirect URI.
 * persist (boolean, default: `true`): Flag if the tokens should be persisted in the `store`.
 * store ([Storage](http://www.w3.org/TR/webstorage/#storage), default: `window.localStorage`): 
