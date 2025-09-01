# WICKET API (Fastify Backend)

This is the backend service of **WICKET**, built with [Fastify](https://fastify.dev/) and [TypeScript](https://www.typescriptlang.org/). It is designed to power WICKET’s authentication system by handling core logic, database interactions, and API endpoints for the frontend or any compatible client.

## Project Status

🚧 **Early Development Stage** 🚧

- The project is currently in its **very early stages of development**.
- **Containerization and deployment workflows are not yet available** but are planned for the future.
- Steps to run a **beta server** will be added once the project matures.

At this point, the codebase is focused on establishing structure, architecture, and conventions for long-term scalability.

## Features (Planned)

The API will support:

- Modular domain-driven structure (e.g., authentication, user management, sessions)
- PostgreSQL with Prisma ORM for persistence
- Valkey (Redis-compatible) for caching and session handling
- Strict validation using Zod
- JWT-based stateless authentication with secure HTTP-only cookies
- Support for TOTP, OTP, Passkeys, OAuth providers, and more (future plans)

## Architecture

- **Fastify** is used as the web framework for speed and modularity.
- **Domain separation** ensures that different features (auth, sessions, profiles, etc.) are maintained independently for scalability.
- **TypeScript-first** development ensures type safety and maintainability.
- **PostgreSQL + Prisma** provide a reliable and flexible database layer.
- **Valkey** will handle caching and distributed session logic.

This modular structure means developers can extend, replace, or integrate features without major rewrites.

## Development Notes

- Project is in the **planning and scaffolding phase**.
- No production-ready instructions are available yet.
- Contributions will be easier once the core architecture stabilizes.

## License

This project is licensed under the MIT License. See the [LICENSE](../../LICENSE) file for details.
