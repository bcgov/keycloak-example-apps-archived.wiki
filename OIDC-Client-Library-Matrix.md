# OIDC Client Library Matrix

## Background

Evaluation of existing OIDC client libraries to select which example apps we should create for our client teams.

We are evaluating on the following criteria:

- **Being maintained?**
- **Meets feature set**
- **Popularity**
- **Open source**
- **Support for PKCE**
- **Works for SPAs**
- **Comments**

## Findings

### JavaScript

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [passport-keycloak-bearer](https://www.npmjs.com/package/passport-keycloak-bearer)     |  &#10004;              |   &#10004;                | 1889 DL/Week             | &#10004;    | &#10004;                | &#10004;                |                | 
| [sso-express](https://www.npmjs.com/package/@bcgov-cas/sso-express)     |      &#10004;            |      &#10004;              |     127 DL/Week                 | &#10004;    | &#10004; | &#10004;                |                 | 
| [oidc-client](https://www.npmjs.com/package/oidc-client)                            |     &#10004;           |    &#10004;              | 180502 DL/Week             | &#10004;    | &#10004;                |&#10004;                |                | 
| [openid-client](https://www.npmjs.com/package/openid-client)                            |     &#10004;           |    &#10004;              | 940475 DL/Week             | &#10004;    | &#10004;                |               |     For Node.js only.           | 

### TypeScript

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [oidc-client-ts](https://authts.github.io/oidc-client-ts/)     |  &#10004;              |   &#10004;                | 1889 DL/Week             | &#10004;    | &#10004;                | &#10004;                |                | 

### C#/.Net

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [IdentityModel.OidcClient](https://github.com/IdentityModel/IdentityModel.OidcClient)     |  &#10004;              |   &#10004;                | N/A             |     | &#10004;                |                |                | 

### Python

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [JWTConnect-Python-OidcRP](https://github.com/IdentityPython/JWTConnect-Python-OidcRP)     |  &#10004;              |   &#10004;                | 400 DL/Week             |  &#10004;     | &#10004;                |       &#10004;           |                 | 
| [pyoidc](https://github.com/OpenIDC/pyoidc/)     |  &#10004;              |   &#10004;                | N/A            |  &#10004;     | &#10004;                |       &#10004;           |                 | 

### Java

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [Spring Security](https://www.baeldung.com/spring-security-openid-connect)     |  &#10004;              |   &#10004;                | N/A             |  &#10004;     | N/A                |                 |                 | 

### AngularJS

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [angular-auth-oidc-client](https://github.com/damienbod/angular-auth-oidc-client)     |  &#10004;              |   &#10004;                | 28000 DL/week             |  &#10004;     | &#10004;                |    &#10004;              |                 | 

### Notes

- [Belle](https://github.com/nikgraf/belle) was briefly considered, but dropped after seeing it's lack of maintenance

## Decision

The critrion of fully themeable css will make it challenging to extend an existing library. While useful design, testing and accessibility practices can be re-used, we have chosen to incorporate what we can into our library as opposed to extending an existing library.