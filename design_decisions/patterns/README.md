
# Guide for Common Elements Across Portals

[TL;DR: Figma Templates](./templates/figma.md)

We value contributions and feedback and want you to contribute effectively. To make your experience as smooth as possible, [please reach out to us first][contrib].

## How to read this guide
Throughout this document, you will see HTML structures containing tokens like `{{ my_design_token }}`. This logicless syntax represents dynamic data.
- **For Designers:** These tokens represent the elements or text nodes that need to be accounted for in your designs.
- **For Developers:** These schemas dictate the strict data contract your React components must accept as props.

> [!WARNING] 
> **_Under construction labels_**
>
> Please note the sections marked with "under construction" symbols: 🚧 🏗️ 👷🏾‍♀️ 🦺 ⚠️
> This document will point out the work in progress using construction symbols.


# Contents

- [Pages](#pages)
- [Templates](#templates)
  - [Footer](#footer-template)
  - [Header structure](#header-template)
  - [Error pages](#error-pages)
- [Landmarks (Organisms)](#landmarks-organisms)
  - [Header](#header)
  - [Footer](#footer)
  - [User profile/account controls](#account-settings)
  - [Menu options](#menu-options)
- [Regions (Molecules)](#regions-molecules)
  - [Authentication Components](#authentication-components)
- [Components (Atoms)](#components-atoms)
- [References](#references)
- [Decision log](#decision-log)

## Pages

- [ ] ⚠️ 🏗️ Terms and conditions
> [!TIP]
> For example, Canada includes the following:
> _[Terms and conditions](https://www.justice.gc.ca/eng/terms-avis/index.html#usa)_.
- [ ] ⚠️ 🏗️ Disclaimer
> [!TIP]
> For example, Illumina includes the following disclaimer:
> _For Research Use Only, Not for use in diagnostic procedures (except as specifically noted)_.
- [ ] ⚠️ 🏗️ Header
- [ ] ⚠️ 🏗️ Footer: see [pending links](#pending-links)
- [ ] ⚠️ 🏗️ User settings
- [ ] ⚠️ 🏗️ Menu


## Templates

### Footer Template
[🔗 definition](#footer) 

 - The [Storybook page for the Footer][sb-footer] shows the component API and implementation details.
 - Every footer label and link, in English and French, is on the [Storybook Translations page][sb-translations].

### Header Template
[🔗 definition](#header) 

 - The [Storybook page for the Header][sb-header] shows the component API and implementation details.

----------------------------------------------

### Login
**Login experience**

The user experience is provided by CILogon. For example:
> [!CAUTION]
> For the actual specifications, visit the IAM documentation. 

```mermaid

sequenceDiagram
    autonumber
    actor User
    participant RA as Research App
    participant CP as CILogon Proxy
    participant IdP as Campus IdP
    participant CO as COmanage / JWT

    User->>RA: Attempts to access app
    RA->>CP: Redirect to Proxy
    CP->>User: Prompt for Institution Discovery
    User->>CP: Selects Campus
    CP->>IdP: Select & Redirect
    IdP->>User: Prompt for Credentials
    User->>IdP: Authenticates
    IdP->>CO: SAML Assertion (AuthnResponse)
    Note over CP,CO: CILogon and COmanage process claims/groups
    CO->>RA: Issue Token (JWT)
    RA->>User: Grant Access
```

After attempting to access the app, the user will be redirected to their institution. We cannot know exactly what the institution's login components look like, but they might be similar to the following example.


```
<section> // inside main
  {{Header and welcoming message}}
  <form>
    {{ Enter your email }}
    {{ Sign up or sign in submit button }}
  </form>
  {{ List of sign up or sign in options  }} // passkey, Google, Institution...
  {{ By proceeding, you agree to the Terms of Service and Privacy Notice }}
</section>
```

**After submitting the form**

```
<section> // inside main
  {{Header and welcoming message}}
  <form>
    {{ your email }} // non-editable hidden field
    {{ your password }} // hidden field if required
    {{ Sign in submit button }}
  </form>
  {{ By proceeding, you agree to the Terms of Service and Privacy Notice }}
  {{ Use a different account link }}
  {{ Forgot password link  }} // only visible if user exists
</section>
```
**You will then be redirected to the PCGL application.**

----------------------------------------------

### Error pages

The error page displays a user-friendly error message followed by the HTTP status code.
```
<main>
{{ Header with the Response status text group }} //  Page not found 
{{ Instructions to go back - Link}}
{{ response status code and specific text}}
{{ Report and feedback form}} // Is this page useful? Yes No [Report a problem Form ]
</main>
```
The form could be something like:
```
Help us improve [Name of service]
Do not include personal or financial information, such as your Social Insurance Number (SIN) or credit card details.
What were you doing?
What went wrong?
```

----------------------------------------------


## Landmarks (Organisms)

### Header

For the header, we can organize the elements as follows:

```html
{{ accessibility_links }}
<header>
  {{ image_logo }}
  {{ authentication_components }}
</header>
```

> [!NOTE]
> _Which elements are mandatory and which are optional?_
> 
> The [**authentication component**](#authentication-components) is a MUST.
>
> The **skip links component** is a MUST.
>
> The rest of the elements are optional.

----------------------------------------------

### Account Settings
<details>
<summary><b>🚧 Account settings (Work in Progress)</b></summary>

The settings page will have two sections: User Profile and Security, as well as a link to delete the account.
What information is available? `voPerson`?
This might not be relevant because the user technically will not have an account.
</details>

For the account settings, we can organize the elements as follows:

```html
<main>
  <section>
    {{ user_profile }}
  </section>
  <section>
    {{ security }}
  </section>
  <section>
    {{ API_tokens }}
  </section>
  {{ delete_account }}
</main>
```

----------------------------------------------

### Footer
Definition of elements inside the footer.

For the elements inside a footer, let's combine our requirements with established best practices, such as the UK Government Design System and Nielsen Norman Group guidelines, which outline what users typically look for in a footer.

 - Contextual header and links.
 - Secondary header and navigation items.
 - Links to our services, Terms and conditions and Contact.
 - Meta information and funding recognition.
 - Platform independent band to include logo or licensing.

Labels and links live in `@repo/ui`; see the [Storybook Translations page][sb-translations] and the [Footer docs][sb-footer].

**Funding acknowledgement assets**

> [!NOTE]
> [CIHR](mailto:communications@cihr-irsc.gc.ca) provides the asset for the acknowledgement of funding.
> `fip_wordmark.png`
> <img src="./pages/fip_wordmark.png" alt="CIHR logo" style="background: white;" />

> [!WARNING]
> The logo we are using as of October 2026 will likely change in the future.
> <img src="./pages/cihr_logo_footer.png" alt="CIHR logo" style="background: black;" />

#### Pending links
These links are not defined yet in `@repo/ui`:
- `policies`
- `privacy`
- `termsConditions`
- `dataSubmissionSystem`
- `dacoPlatform`
- `researchPlatform`

----------------------------------------------

## Regions (Molecules)
- [ ] 🚧 Contextual header and links
- [ ] 🚧 Secondary header and navigation items
- [ ] 🚧 API Tokens list

### Menu options
Currently, there is one element for toggling the language.

----------------------------------------------

### Authentication Components
**User profile/account controls**
Before logging in, we must show the **CILogon Identity Provider Button** in the header.
After logging in, the header shows the user menu instead of the **CILogon Identity Provider Button**.
```
<details> // Hamburger button with two elements "My settings" and "Sign out"
<summary>{{ user name }}</summary>
{{  My Settings  }}
{{  Log Out  }}
</details>
```

Definition of authentication component elements.


> [!NOTE]
> _Which elements are mandatory and which are optional?_
>
> The **CILogon Identity Provider Button** is a MUST.


**Login / Sign In / Sign Out / Log Out**

The login experience is provided by the CILogon Identity Provider. For example, see the [CILogon example](https://cilogon.org/example/).


> [!TIP]
> CILogon has several [customization options][cilogon-config] that change the behavior and content of the CILogon website.

----------------------------------------------

### My Profile / Account Settings
The authentication settings are managed by the identity provider organization.

## References

### Design Guidelines
- [GC Design System](https://design-system.canada.ca/)
- [GOV.UK Design System](https://design-system.service.gov.uk/)
- [Nielsen Norman Group: Footers](https://www.nngroup.com/articles/footers/)

### Authentication (CILogon)
- [CILogon Device Setup][cilogon-device]
- [CILogon Skin Customization][cilogon-skin]
- [CILogon Configuration Example][cilogon-config]

### Internal Documentation
- [Contribution Guidelines][contrib]
- [Storybook: Translations][sb-translations]
- [Storybook: Footer][sb-footer]
- [Storybook: Header][sb-header]


## Decision log

### 2026-12-15 Footer
- Footer text and links moved to the `@repo/ui` translations; see the [Storybook Translations page][sb-translations].
- Six links are pending: `policies`, `privacy`, `termsConditions`, `dataSubmissionSystem`, `dacoPlatform`, `researchPlatform`.
- The CIHR logo now links to CIHR, with alt text "Canadian Institutes of Health Research".
- French text fixed to "soutenue".
- Unused keys `footer.meta.logoText` and `footer.section.resources` removed.
- `pages/footer.md` folded into this README; the copied label and link files were deleted.
- `pages/labels_and_links_structure.json` is kept as a historical snapshot and is not maintained.



[contrib]: ./docs/CONTRIBUTING.md
[cilogon-device]: https://www.cilogon.org/device
[cilogon-skin]: https://www.cilogon.org/skins#h.52ndu647pi2y
[cilogon-config]: https://cilogon.org/skin/config-example.xml
[menu_options]: ./#
[search_bar]: ./#
[sb-translations]: https://pan-canadian-genome-library.github.io/pcgl-common-react-components/?path=/docs/pcgl-translations--docs
[sb-footer]: https://pan-canadian-genome-library.github.io/pcgl-common-react-components/?path=/docs/pcgl-footer--docs
[sb-header]: https://pan-canadian-genome-library.github.io/pcgl-common-react-components/?path=/docs/pcgl-header--docs
