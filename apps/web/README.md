# WICKET Web Application

This directory contains the **frontend application** for WICKET. It is the user-facing interface where users can sign up, log in, and manage their authentication settings.

---

## Overview
The frontend is built with modern web technologies and is designed to be **simple, modular, and fully customizable**. While this repository provides the default web application for WICKET, you are not limited to it—you can create your own frontend and integrate it with the WICKET backend using the provided APIs.

---

## Key Features (Planned)
- **User Authentication Flows**: Sign up, log in, password reset, and logout.
- **Support for Multiple Authentication Methods**: Passkeys, TOTP, OTPs, social logins, and more.
- **Account Management**: Manage user profiles, devices, and security preferences.
- **Two-Factor Authentication (2FA)**: Enable or disable additional security methods.
- **Responsive UI**: Works across desktops, tablets, and mobile devices.

---

## Modular Design
WICKET is designed with modularity in mind:
- The **frontend** is a standalone application that communicates with the WICKET **backend APIs**.
- This separation means you can:
  - Replace or customize the UI as needed.
  - Build your own frontend from scratch using the API design.
  - Integrate WICKET into an existing project without being tied to the provided UI.

This approach ensures developers retain full flexibility while still having a ready-to-use default frontend.

---

## Technology Stack (Planned)
- **Next.js 15** with TypeScript for modern, scalable frontend development.
- **Tailwind CSS** for styling and responsive layouts.
- **ShadCN/UI** for consistent and accessible components.
- **Framer Motion** for smooth animations.

---

## Configuration
The web application will respect the central project configuration:
- `.env`: Used to connect with backend services (API URLs, keys, etc.).
- `config` file: Defines which authentication methods are enabled (e.g., disable Google login, enforce TOTP).

---

## Development Setup (Planned)
Instructions for running the frontend locally will be provided once the project reaches a usable stage. This will typically include:
1. Install dependencies using `pnpm install`.
2. Run the development server with `pnpm dev`.
3. Connect the app to a running instance of the WICKET backend.

---

## Extending the Frontend
If you want to create your own frontend:
- Use the WICKET backend API for all authentication flows.
- Follow the API design documented in the main repository.
- You can choose any framework (React, Vue, Angular, etc.) as long as it communicates with the backend correctly.

---

## Current Status
The frontend is under active development. Features and setup instructions are subject to change as the project evolves.