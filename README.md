# WICKET

**An open-source, self-hosted authentication system**

**Note:** WICKET is currently in development. Everything described here is part of the planned design and may change as the project evolves.

---

## What is WICKET?
WICKET is a free, open-source, and self-hosted authentication system designed to provide an alternative to closed-source, paid providers such as Clerk or Auth0. It allows developers and businesses to retain full control over authentication without vendor lock-in, hidden costs, or reliance on third-party services.

---

## Vision
- Make authentication easy, secure, and scalable for everyone—from individual developers to large enterprises.
- Support a wide range of authentication methods while remaining fully self-hosted.
- Provide a plug-and-play solution that can be integrated into projects with minimal setup.

---

## Planned Authentication Methods
As WICKET is still under development, the following methods are planned for support:
- Username and password
- Email OTP and SMS OTP
- TOTP (Google Authenticator, Authy, etc.)
- Passkeys (passwordless login)
- Social logins (Google, GitHub, Microsoft)
- Two-Factor Authentication (2FA)
- Single Sign-On (SSO) and SAML 2.0
- Hardware device authentication and WebAuthn

---

## Planned Technical Design
- **Monorepo with Turborepo**: All services maintained in a single codebase for scalability and consistency.
- **Cross-site authentication**: Ability to host WICKET on subdomains such as `auth.example.com` or `accounts.example.com`, with seamless login across the entire platform.
- **JWT-based sessions**: Secure access and refresh tokens for fast authentication, following industry best practices.
- **Simple configuration**: Developers will only need to manage two files:
  - `.env`: Contains secrets (e.g., Redis, Postgres, keys).
  - `config`: Controls project options such as enabled login methods, 2FA requirements, and feature toggles.

---

## Documentation
The documentation will cover the following topics:
- Authentication methods
- Project design
- API design
- Setup and configuration
- Deployment and scaling

---

## Inspiration and Competition
WICKET is inspired by modern authentication providers like Clerk, Auth0, and Firebase Auth. However, it is being built with an open-source philosophy: transparent, secure, and free to self-host.

---

## Current Status
- Development has recently started.
- All features described are currently planned, not yet implemented.
- Progress and updates will be shared regularly as the project develops.

---

## Contributing
WICKET is an open-source, community-driven project. Contributions, feedback, and suggestions will be welcome once the project reaches a stable phase.

---

## License
This project is licensed under the [MIT License](LICENSE).