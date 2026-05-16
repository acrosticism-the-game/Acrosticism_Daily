# Acrosticism Mobile - Test Credentials

No seeded admin/user accounts exist. The app supports:

- **Anonymous play**: POST /api/auth/anonymous with `{nickname: "..."}`
- **Email/password registration**: POST /api/auth/register with `{email, password, nickname}`
- **Email/password login**: POST /api/auth/login with `{email, password}`

Test accounts can be freely created via /api/auth/register at runtime by the testing agent.
Suggested test credentials to use:
- email: `tester@acrosticism.com`
- password: `Test1234!`
- nickname: `Tester`
