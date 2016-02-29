To configure this plug-in to use ReadyConnect use following settings:

* Login Type: Set it to ReadyConnect button on login form.
* Client ID: This should be the unique application identifier that you registered at members.readysignon.com.
* Client Secret Key: This should be the shared secret that you provided for the application registered at members.readysignon.com.
* OpenID Scope: openid profile rso_identity email
* Login Endpoint URL: https://readyconnectsvc.readysignon.com/connect/authorize
* Userinfo Endpoint URL: https://readyconnectsvc.readysignon.com/connect/userinfo
* Token Validation Endpoint URL: https://readyconnectsvc.readysignon.com/connect/token
* Identity Key: preferred_username