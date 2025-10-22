`Eluvio content fabric login and refresh`
`see our docs at: https://host-76-74-28-227.contentfabric.io/as/docs/index.html#`

`we will discuss two methods:`

`login using a jwt, getting an access token`
`get a new access token using a refresh token`
`access tokens are more specifically called "client-side access tokens", or CSATs, to differentiate them from other types of tokens, eg, write tokens.`

`1) Login using a JWT obtained via an OAuth flow`
`the login openAPI doc is here:`

`https://host-76-74-28-227.contentfabric.io/as/docs/index.html#/Wallet/wlt-jwt-login-and-sign-handler`

`it takes a JWT in the header as`

`Authentication: Bearer ey....`
`and a POST body with`

`{`
  `"ext": {`
    `"additionalProp1": {}`
  `},`
  `"nonce": "string",`
  `"tid": "string"`
`}`
`these items are:`

`ext: allows a caller to embed arbitrary json inside the token metadata`
`nonce: this is used for refreshing below; this should be an app- and device-specific identifier, stored much like a session cookie`
`tid: tenant ID; set this to your assigned Tenant Identifier, of the form iten____.`
`you can find it in your Profile at https://contentfabric.io/profile`
`the POST returns the following:`

`{`
  `"error": "string",`
  `"existing_tokens": [`
    `{`
      `"expires_at": "string",`
      `"ip_addr": "string",`
      `"issued_at": "string",`
      `"nonce": "string",`
      `"user_addr": "string",`
      `"user_agent": "string"`
    `}`
  `],`
  `"expires_at": 0,`
  `"limits": {`
    `"allow_empty_nonce": true,`
    `"issuer": "string",`
    `"max_tokens_per_user": 0`
  `},`
  `"message": "string",`
  `"refresh_token": "string",`
  `"sub": "string",`
  `"token": "string",`
  `"user_addr": "string"`
`}`
`the items in here are:`

`existing_tokens: lists the other devices this user has logged into`
`expires_at: unix time in millis when the CSAT in the "token" field expires`
`limits: annotates he number of allowed outstanding sessions per user, for your Tenant ID`
`refresh_token: to be submitted below to get a fresh CSAT`
`sub: the users "subject" or "identity", as per the JWT`
`token: the CSAT; this should be used in all Bearer Auth calls done as the user`
`user_addr: eluvio unique address of the user`
`message: informational message about success/failure`
`error: only set on non-200; includes more details on the error, for developer use`
`2) Token refresh`
`the refresh openAPI doc is here:`

`https://host-76-74-28-227.contentfabric.io/as/docs/index.html#/Wallet/wlt-csat-refresh`

`the POST takes a CsatRefreshTokenRequest:`

`{`
  `"exp": 0,`
  `"last_csat": "string",`
  `"nonce": "string",`
  `"refresh_token": "string"`
`}`
`these items are:`

`refresh_token: the refresh_token from the response to the above`
`last_csat: the token from the response to the above`
`nonce: must be the same nonce as used in the REQUEST to the above (keep it hidden except wen submitted here)`
`exp: optional expiration time, in secs from now`
`and in response, you will get exactly the same results as from the login API, above, including a new CSAT token, and, a new refresh_token`

@elv-michelle
Comment

