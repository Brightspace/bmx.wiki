BMX, as currently implemented works as follows:
- User authenticates against the Okta Identity Provider.
- AWS STS is used to exchange SAML from okta for IAM Access tokens. (https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_enable-console-saml.html)


[[assets/BMX_Workflow.png]]