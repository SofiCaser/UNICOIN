# UniCoin — Secure Software Engineering

[![Security checks](https://github.com/SofiCaser/UNICOIN/actions/workflows/security.yml/badge.svg)](https://github.com/SofiCaser/UNICOIN/actions/workflows/security.yml)

Academic team project developed at the University of Málaga. UniCoin demonstrates a workflow for uploading study notes, teacher validation, notifications and the issuance of token credentials.

This fork is maintained as part of Sofia Casermeiro's technical portfolio. It is an educational prototype, not a production-ready financial or authentication system.

## Architecture

```mermaid
flowchart TD
    A[Web interface] --> B[Flask application]
    B --> C[Credential management]
    B --> D[Upload and validation]
    D --> E[Token issuance and notifications]
    C --> F[(SQLite)]
    D --> F
    E --> F
```

## Security engineering

| Control | Implementation |
| --- | --- |
| Password protection | PBKDF2-HMAC-SHA256, 210,000 iterations and random 16-byte salts |
| Hash verification | Constant-time comparison using hmac.compare_digest |
| Teacher sessions | Cryptographically generated tokens with a 900-second default lifetime |
| Database access | Parameterised SQL queries |
| Secure design | Strategy Factory, Secure Proxy and Design by Contract |
| Static analysis | Bandit and optional SonarQube integration |

See [credential management](src/credenciales.py), [database access](src/database.py), and [contracts](src/contratos.py).

## Individual contribution

My academic work focused on credential management, session-token handling, security test-driven development (STDD), secure design patterns and static analysis. The wider application was developed collaboratively; this portfolio does not claim sole authorship.

## Run locally

Use an isolated development environment and synthetic data only.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

The application uses SQLite and demo users. Do not expose the demo server to the public internet.

## Security testing

```bash
python -m unittest -v tests.test_iteracion
python scripts/check_quality.py
```

To require a locally installed SonarQube scanner:

```bash
python scripts/check_quality.py --require-sonar
```

The original project documentation reports 43 passing tests and no Bandit findings in its last local run. These are historical results, not a fresh independent test or a guarantee of security. Regression tests include SQL injection attempts against authentication and filtering, and handling of untrusted titles as literal data.

## Limitations and next steps

- Review demo credentials and authentication/authorization boundaries before any deployment.
- Keep generated databases, uploaded documents and Python bytecode out of version control; review existing history for sensitive data.
- Reassess password hashing parameters against current guidance and consider migration support.
- Review storage and revocation of session tokens, audit-log integrity across restarts, and upload handling.
- Add reproducible CI security checks and dynamic application security testing.

## Academic context

University of Málaga — Cybersecurity and Artificial Intelligence, Secure Software coursework. Original team contributions and Git history are retained. The [academic documentation](docs/) provides further context.
