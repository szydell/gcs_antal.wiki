
# GCS Antal

<p align="center">
  <img src="https://github.com/szydell/gcs_antal/blob/main/img/logo_antal.png?raw=true" alt="GCS Antal Fox Logo" width="200">
</p>

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10566/badge)](https://www.bestpractices.dev/projects/10566)

## What is GCS Antal?

GCS Antal is a lightweight authentication microservice that bridges NATS `auth_callout` authentication with GitLab Personal Access Tokens. It enables teams to use their existing GitLab credentials to securely access NATS messaging channels.

## Problem Statement

Managing multiple authentication systems for distributed applications can be complex and error-prone. GCS Antal eliminates this challenge by leveraging GitLab's existing authentication system to control access to NATS messaging.

### Benefits

- **Single Credential Management**: Users only need to manage their GitLab tokens
- **Familiar Administration**: Access control through GitLab's well-known interface
- **Identity-Based Access**: Messaging permissions automatically mapped to GitLab identity
- **Immediate Revocation**: Revoking GitLab access automatically revokes messaging access

## Key Features

- **Simplified Authentication**: Use GitLab PATs for NATS authentication
- **Flexible Permissions**: Configure publish/subscribe permissions in YAML
- **Template-Based Access Control**: Dynamic permissions based on user identity
- **Monitoring Ready**: Built-in health checks and Prometheus metrics
- **Easy Configuration**: Simple YAML-based setup

## Core Components

- **NATS Integration**: Connects to NATS server via `auth_callout` mechanism
- **GitLab API Client**: Validates Personal Access Tokens against GitLab
- **Permission Manager**: Applies configured access rules to authenticated users
- **Health & Metrics**: Provides operational visibility through HTTP endpoints

## Project Status

GCS Antal is in early development, but the core authentication functionality is implemented.

## Learn More

For detailed information about the project, please visit the dedicated documentation pages:

- [Configuration Guide](https://github.com/szydell/gcs_antal/wiki/Configuration-Guide) - Setting up and configuring GCS Antal
- [Testing Documentation](https://github.com/szydell/gcs_antal/wiki/Testing-Documentation) - Running tests and validation
- [Contribution Guidelines](https://github.com/szydell/gcs_antal/wiki/Contribution-Guidelines) - How to contribute to the project

## License

GCS Antal is released under the [MIT License](https://github.com/szydell/gcs_antal/blob/main/LICENSE).

