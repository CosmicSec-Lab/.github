# Contributing to CosmicSec-Lab

First off, thank you for considering contributing to CosmicSec-Lab! We are an open-source, non-profit organization dedicated to building the next generation of universal cybersecurity intelligence tools.

It's people like you that make CosmicSec such a powerful platform for the community.

## 🌌 The Ecosystem Architecture

CosmicSec-Lab operates as a multi-repository ecosystem. Before contributing, please ensure you are targeting the correct repository:

*   **[`cosmicsec-core`](https://github.com/CosmicSec-Lab/cosmicsec-core):** The API Gateway, authentication, caching, and NATS JetStream broker.
*   **[`cosmicsec-web`](https://github.com/CosmicSec-Lab/cosmicsec-web):** The React/Vite "GuardAxisSphere" frontend dashboard.
*   **[`cosmicsec-services`](https://github.com/CosmicSec-Lab/cosmicsec-services):** The fleet of scanning, reporting, integration, and bug-bounty microservices.
*   **[`cosmicsec-ai`](https://github.com/CosmicSec-Lab/cosmicsec-ai):** The "Helix AI" reasoning engine and LangChain integrations.
*   **[`cosmicsec-deploy`](https://github.com/CosmicSec-Lab/cosmicsec-deploy):** Master Docker Compose manifests and infrastructure orchestration.

## 🛠️ How to Contribute

### 1. Reporting Bugs
*   Check if the bug has already been reported in the specific repository's issue tracker.
*   If not, open a new issue.
*   Provide a clear and descriptive title.
*   Include steps to reproduce the issue, expected behavior, and actual behavior.
*   If applicable, include screenshots or logs.

### 2. Suggesting Enhancements
*   Enhancements should be proposed via the issue tracker using the `enhancement` label.
*   Explain *why* this enhancement would be useful to most users.
*   Provide a mock-up or design document if applicable.

### 3. Pull Requests
1.  **Fork** the specific repository.
2.  **Create a branch** for your feature or bugfix (`git checkout -b feature/amazing-feature`).
3.  **Commit** your changes following Conventional Commits (`feat: added new scan module`).
4.  **Push** to your fork (`git push origin feature/amazing-feature`).
5.  **Open a Pull Request** against the `main` branch of the upstream repository.

## 💻 Development Environment Setup

To run the entire platform locally for testing:
1.  Clone all repositories into a single master directory (e.g., `CosmicSec/`).
2.  Navigate to `cosmicsec-deploy`.
3.  Run `docker compose up --build -d`.
This will orchestrate the API Gateway, Frontend, AI Services, and all databases simultaneously.

## 📜 Code of Conduct
Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.

## ❓ Need Help?
If you have any questions or need guidance on where to start, feel free to open a Discussion on GitHub or reach out to the core maintainers.
