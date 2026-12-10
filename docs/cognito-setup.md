# Amazon Cognito setup (FE-02)

## Status and scope

The developer reports that Amazon Cognito was configured manually through AWS Console in `ap-southeast-1`, and that registration, email verification, and Hosted UI login were tested successfully. The settings below record the developer-provided configuration; Codex has not inspected the AWS account or independently verified these settings or tests.

FE-02 documents infrastructure setup only. The React application still displays the FE-01 welcome screen. Login/Register UI, Cognito SDK integration, React SRP authentication, OAuth callback processing, and JWT handling are not implemented. **Successful Hosted UI testing does not yet validate React SRP integration or JWT handling.**

## User pool

| Setting | Configured value |
| --- | --- |
| Name | `flashticket-user-pool-dev` |
| Region | `ap-southeast-1` |
| Feature plan | Lite |
| Branding | Hosted UI (Classic) |
| Sign-in identifier | Email |
| Self-registration | Enabled |
| Automatic email verification | Enabled |
| Required attributes | `email` |
| Account recovery | Email only |
| Device tracking | Disabled |

## Password policy

| Setting | Configured value |
| --- | --- |
| Minimum length | 8 characters |
| Uppercase letters | Required |
| Lowercase letters | Required |
| Numbers | Required |
| Special characters | Required |
| Temporary password expiration | 7 days |

## Multi-factor authentication

| Setting | Configured value |
| --- | --- |
| MFA enforcement | Optional |
| MFA method | Authenticator apps (TOTP) |
| SMS MFA | Disabled |

## App client

| Setting | Configured value |
| --- | --- |
| Name | `flashticket-web-client` |
| Application type | Single-page application (public client) |
| Client secret | None |
| `ALLOW_USER_SRP_AUTH` | Enabled |
| `ALLOW_REFRESH_TOKEN_AUTH` | Enabled |
| Other explicit authentication flows | Disabled |
| Authentication session duration | 3 minutes |
| Access token expiration | 60 minutes |
| ID token expiration | 60 minutes |
| Refresh token expiration | 5 days |
| Token revocation | Enabled |
| Prevent user existence errors | Enabled |

These explicit authentication flows apply to Cognito API authentication; they are distinct from the Hosted UI OAuth grant configuration. Enabling SRP on the app client does not implement or test SRP in React.

## Hosted UI

| Setting | Configured value |
| --- | --- |
| Callback URL | `http://localhost:5173/` |
| Sign-out URL | `http://localhost:5173/` |
| OAuth grant type | Authorization code grant |
| Identity provider | Cognito user pool |
| Scopes | `openid`, `email`, `profile` |

The developer configured the Hosted UI domain in AWS Console; its actual value is intentionally omitted here. Retrieve it from the existing pool when testing. Local HTTP is for development; future deployed application URLs must use HTTPS. No production URLs or resources are configured by this task.

## Local environment configuration

From the repository root, copy the template only if `web/.env.local` does not already exist. Preserve any existing local values.

```powershell
# Windows PowerShell
if (-not (Test-Path -LiteralPath web/.env.local)) {
  Copy-Item -LiteralPath web/.env.example -Destination web/.env.local
}
```

```bash
# macOS / Linux
if [ ! -e web/.env.local ]; then
  cp web/.env.example web/.env.local
fi
```

Edit these entries locally using the existing pool's details from AWS Console. The angle-bracket values below are placeholders, not usable identifiers:

```dotenv
VITE_AWS_REGION=ap-southeast-1
VITE_COGNITO_USER_POOL_ID=<your-user-pool-id>
VITE_COGNITO_CLIENT_ID=<your-public-app-client-id>
```

Leave unrelated API and WebSocket entries unchanged. Restart Vite after editing environment files. The welcome screen does not consume these values yet.

Vite exposes `VITE_` variables to the browser. Pool and public client identifiers are configuration, not authorization credentials. Never add passwords, AWS credentials, client secrets, authentication codes, access tokens, refresh tokens, private keys, or TOTP setup secrets to these variables, documentation, screenshots, or Git. This SPA app client has no client secret.

`web/.env.local` must remain ignored and untracked. `web/.env.example` must remain tracked with empty identifier placeholders. Check from the repository root:

```bash
git check-ignore -v web/.env.local
git ls-files -- web/.env.local
git ls-files --error-unmatch web/.env.example
```

The first command should identify a matching ignore rule; the second should print nothing; the third should print `web/.env.example`. Ignore rules do not protect a file that is already tracked.

## Manual test procedure

These are instructions for a developer with access to the existing pool and a test email inbox. They are not a record of Codex executing AWS tests. Do not copy sensitive test values into an issue or commit.

1. **Prepare the local callback.** From `web/`, run `npm run dev -- --port 5173 --strictPort`. Confirm `http://localhost:5173/` serves the welcome screen. Strict port mode avoids an unnoticed change to the documented callback port.
2. **Open the existing Hosted UI.** In AWS Console, select Singapore (`ap-southeast-1`), open `flashticket-user-pool-dev`, and select app client `flashticket-web-client`. Open its Hosted UI login page (the console may label this action “View login page”). Verify the login request uses the existing client, authorization code grant (`response_type=code`), the configured callback URL, and scopes `openid email profile`. Use a fresh private browser session to avoid an existing login masking the test.
3. **Register a user.** Select the Hosted UI sign-up option. Enter a test email you control and a new password that meets all four character requirements and the 8-character minimum. Submit and expect an email verification step. Never record the password.
4. **Verify the email.** Retrieve the verification code privately from the test inbox and enter it in Hosted UI. Expect successful confirmation. Never save the code in documentation or test output.
5. **Check the user in Cognito Console.** Open the pool's Users list, locate the test account, and confirm user status is `CONFIRMED` and `email_verified` is `true`. Record only pass/fail, without personal details.
6. **Log in.** In a fresh private browser session, reopen the Hosted UI for the same app client and sign in with the confirmed account. If this account has already enrolled optional TOTP MFA, complete its authenticator challenge privately. Optional MFA does not mean every new account must receive a challenge.
7. **Check callback redirection.** Expect the browser to return to `http://localhost:5173/` with an authorization `code` query parameter after successful sign-in. Inspect its presence only; do not copy the complete URL or code into reports or screenshots. The React welcome screen should render. It does not exchange the code for tokens or establish an application session.

### Test evidence and limits

| Check | Evidence/status |
| --- | --- |
| User registration | Developer-reported successful manual test |
| Email verification | Developer-reported successful manual test |
| Hosted UI login | Developer-reported successful manual test |
| Callback redirection | Procedure documented; no separate developer result supplied; not executed by Codex |
| `CONFIRMED` status and `email_verified` attribute | Procedure documented; no separate developer result supplied; not inspected by Codex |
| React SRP integration and JWT handling | Not implemented or validated |
| Optional TOTP, recovery, revocation, and token expiration behavior | Configuration recorded; behavior not independently tested by Codex |

Codex's local FE-02 checks cover ESLint, the production build, Git status, whitespace, environment-file tracking/ignore rules, and a pattern-based review of tracked content for sensitive material. Passing lint/build checks verifies the existing frontend still builds; it is not a browser authentication test or an exhaustive security audit. The completion report records the actual command results.

Future React authentication work must separately test SRP where used, session and error handling, and JWT lifecycle behavior. A future OAuth integration also needs callback/state validation and authorization code exchange with PKCE; none of that is validated by reaching the current welcome screen.

## AWS references

- [App client settings and public clients](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html)
- [Authorization endpoint, code grant, callback parameters, and PKCE](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html)
