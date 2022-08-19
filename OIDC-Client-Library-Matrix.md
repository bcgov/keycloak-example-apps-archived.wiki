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
| [sso-express](https://www.npmjs.com/package/@bcgov-cas/sso-express)     |      &#10004;            |      &#10004;              |     127 DL/Week                 | &#10004;    | &#10004; | &#10004;                |      Being used by some community teams.           | 
| [oidc-client](https://www.npmjs.com/package/oidc-client)                            |     &#10004;           |    &#10004;              | 180502 DL/Week             | &#10004;    | &#10004;                |&#10004;                |                | 
| [openid-client](https://www.npmjs.com/package/openid-client)                            |     &#10004;           |    &#10004;              | 940475 DL/Week             | &#10004;    | &#10004;                |               |     For Node.js only.           | 
| [keycloak-js](https://www.npmjs.com/package/keycloak-js)                            |     &#10004;           |    &#10004;              | 222218 DL/Week             | &#10004;    | &#10004;                |       &#10004;         |     Keycloak supported in their documentation.           | 

### TypeScript

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [oidc-client-ts](https://authts.github.io/oidc-client-ts/)     |  &#10004;              |   &#10004;                | 1889 DL/Week             | &#10004;    | &#10004;                | &#10004;                |                | 
| [sso-express](https://www.npmjs.com/package/@bcgov-cas/sso-express)     |      &#10004;            |      &#10004;              |     127 DL/Week                 | &#10004;    | &#10004; | &#10004;                |      Being used by some community teams. Works for TypeScript.           | 
| [keycloak-js](https://www.npmjs.com/package/keycloak-js)                            |     &#10004;           |    &#10004;              | 222218 DL/Week             | &#10004;    | &#10004;                |       &#10004;         |     Keycloak supported in their documentation. Works for TypeScript.           | 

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
| [Spring Security](https://www.baeldung.com/spring-security-openid-connect)     |  &#10004;              |   &#10004;                | N/A (Very popular)             |  &#10004;     | N/A                |                 |                 | 
| [SpringBoot ](https://www.keycloak.org/docs/latest/securing_apps/index.html#_spring_boot_adapter)     |  &#10004;              |   &#10004;                | N/A (Very popular)             |  &#10004;     | N/A                |                 |                 | 



### AngularJS

| Library                                                 | Being Maintained? | Meets feature set | Popularity | Open source | Support for PKCE | Works for SPAs | Comments|
| ------------------------------------------------------- | ----------------------- | -------------------------- | -------------------- | ----------- | ----------------------- | ----------------------- | ----------------------- |
| [angular-auth-oidc-client](https://github.com/damienbod/angular-auth-oidc-client)     |  &#10004;              |   &#10004;                | 28000 DL/week             |  &#10004;     | &#10004;                |    &#10004;              |                 | 

### Notes

- Libraries being considered which were not maintained are not included in this list.