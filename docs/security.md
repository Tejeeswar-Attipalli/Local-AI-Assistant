# Security Considerations

## 1. Overview

Security was an important consideration when deploying the local AI infrastructure.

The system combines a locally hosted language model, an AI agent framework, external service integrations, and remote access.

Because the agent can interact with external services and potentially perform actions through connected tools, protecting the host system and authentication credentials is essential.

This document describes the security measures and design decisions used in the deployment.

## 2. Local API Exposure

### Ollama API

Ollama is configured to communicate locally through:

```text
http://127.0.0.1:11434/v1
```

The loopback address restricts this connection to the local machine under the current configuration.

This allows Hermes to communicate with Ollama without intentionally exposing the inference API to other network devices.

The Ollama API should not be bound to a public-facing network interface unless an additional, properly secured access architecture is implemented.

## 3. Remote Access Security

### Tailscale

Tailscale provides private network connectivity between the Windows laptop and iPhone.

Both devices must be connected to the same authorized tailnet to reach the private service.

### Tailscale Serve

Tailscale Serve was selected instead of Tailscale Funnel.

The configured proxy forwards HTTPS traffic to the local Hermes Web Access service:

```text
Tailscale HTTPS endpoint
        |
        v
127.0.0.1:9120
```

The Serve configuration is restricted to tailnet access.

### Tailscale Funnel

Tailscale Funnel was deliberately not used.

Unlike Serve, Funnel can make a service reachable from the public internet.

Because Hermes can interact with personal information and external tools, public exposure was unnecessary for this project.

The Funnel configuration was reset during setup and left unconfigured.

## 4. Authentication and Credentials

Authentication credentials must not be committed to the public repository.

The following information should remain private:

- Gmail OAuth tokens.
- API keys.
- Passwords.
- Session cookies.
- Authentication configuration files.
- Private account information.
- Sensitive environment variables.

Screenshots should be reviewed before uploading to GitHub to ensure that credentials and personal information are not visible.

The actual Tailscale hostname and other private network identifiers should also be excluded from public documentation.

## 5. Agent Permissions

Hermes can interact with external tools, which means its permissions should be treated carefully.

Recommended precautions:

- Require confirmation before sending or deleting emails.
- Require confirmation before deleting or modifying files.
- Review commands before allowing consequential system changes.
- Avoid granting unnecessary permissions to external integrations.
- Keep authentication tokens out of prompts and logs.
- Do not execute untrusted commands without reviewing them.

A locally hosted language model does not automatically make all agent actions safe.

The model, agent framework, external tools, and operating system each have their own security considerations.

## 6. Repository Security

The GitHub repository is intended to contain technical documentation and non-sensitive configuration examples.

The following should never be committed:

- Personal email contents.
- OAuth credentials.
- API keys.
- Private configuration files.
- Authentication databases.
- Session data.
- Private Tailscale identifiers.
- Sensitive logs.

A `.gitignore` file should be used to prevent accidental inclusion of sensitive local files.

Example:

```gitignore
# Environment and secret files
.env
.env.*
*.pem
*.key
*.p12

# Authentication and session data
*token*
*credentials*
*session*
*auth*

# Logs
*.log

# Local configuration
config.local.*
secrets/
```

The ignore rules should be reviewed to ensure that they do not accidentally hide useful, non-sensitive project documentation.

## 7. Network Security Verification

The following commands can be used to inspect the Tailscale configuration.

Check the Serve configuration:

```powershell
tailscale serve status
```

Check the Funnel configuration:

```powershell
tailscale funnel status
```

The intended configuration is:

- Serve enabled.
- HTTPS reverse proxy forwarding to the local Hermes service.
- Access restricted to the tailnet.
- Funnel unconfigured.

Tailscale access controls and Hermes authentication should be treated as separate security layers.

## 8. Security Limitations

The measures described here reduce unnecessary network exposure, but they do not guarantee that the entire system is secure.

Potential risks include:

- Compromised tailnet devices.
- Misconfigured agent permissions.
- Malicious or untrusted tool inputs.
- Exposure of authentication tokens.
- Vulnerabilities in installed software.
- Accidental publication of sensitive repository content.

The security of the deployment depends on maintaining the host system, reviewing agent permissions, protecting credentials, and keeping remote access restricted.

## 9. Security Philosophy

The primary security principle behind this project is to minimize unnecessary exposure.

The local inference API remains on loopback, remote access uses a private tailnet, and public Funnel exposure is avoided.

The project also separates public technical documentation from private operational configuration.

Security should remain a consideration throughout the deployment rather than being treated as a final configuration step.
