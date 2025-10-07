## Educational README (Ethical Use Only)

This repository contains a Windows Forms (.NET) sample demonstrating:

- Internationalization basics (Turkish locale and character handling)
- Safe configuration via environment variables
- General guidance for responsibly adding email functionality (opt‑in only)

### Ethics and Responsible Use

This project is provided strictly for educational purposes. Do not use it to collect personal data, monitor users, or send automated emails without explicit, informed consent. Always comply with local laws, platform policies, and institutional ethics guidelines.

Key principles:
- Obtain clear user consent before collecting or sending any data.
- Store no secrets in source code. Use environment variables or a secret manager.
- Log only non‑sensitive, minimal data required for the intended feature.

### Test Video

You can use the following video as a generic test reference while learning and experimenting:

- YouTube test link: [https://youtu.be/tp3R1WgoHoA](https://youtu.be/tp3R1WgoHoA)

### Project Overview

- Target: .NET 8/9 on Windows (Windows Forms)
- Highlights:
  - Sets application culture to `tr-TR` to handle Turkish casing/formatting correctly.
  - Uses OS keyboard layout translation for accurate character mapping.
  - Example email sending is disabled by default and requires explicit configuration via environment variables.

### Prerequisites

- Windows with .NET SDK installed
- Optional (for email testing): a test SMTP account and an app password

### Running the App

From the repository root:

```bash
dotnet run --project games/games.csproj
```

### Optional: Configure Email for Opt‑In Tests Only

Email sending is disabled unless you explicitly provide credentials via environment variables:

- `SMTP_USER` – your SMTP username (e.g., your Gmail address)
- `SMTP_APP_PASSWORD` – your SMTP app password

On PowerShell (user scope):

```powershell
setx SMTP_USER "your-address@example.com"
setx SMTP_APP_PASSWORD "your-app-password"
```

Notes:
- Only trigger email sending from a user‑initiated action (e.g., a button click) during testing.
- Do not hardcode secrets in code or commit them to version control.

### Internationalization Tips (Turkish)

- Set `CultureInfo.DefaultThreadCurrentCulture` and `DefaultThreadCurrentUICulture` to `tr-TR` early in the app startup so that casing and formatting of Turkish characters (such as `i/İ`, `ç`, `ğ`, `ş`, `ö`, `ü`) work as expected.
- Ensure fonts used in the UI support Turkish glyphs.

### Security & Privacy

- Never deploy configurations that automatically collect keystrokes or send data without informed consent.
- Prefer reputable libraries for SMTP (e.g., MailKit) and robust error handling.
- Rotate credentials regularly and remove unused secrets.

### License

For educational use. If you adapt this code, add an appropriate license and attribution.


