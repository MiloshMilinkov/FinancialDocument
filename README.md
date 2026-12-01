# Financial Document API

> **⚠️ View only — not open source.**
> This code is public for viewing only. Copying, modifying, deploying, redistributing or reusing any part of it (code, design, texts or branding), or using it to train AI models, is not allowed without written permission. See [LICENSE](LICENSE).

🌐 Introduction to .NET C# Web API Project:

The goal of this project was to develop a new .NET C# Web API endpoint that allows clients to retrieve financial documents within a suite of applications used for submitting tax returns. 

🔍 Disclaimer: This documentation is my interpretation of the project's objectives and requirements. While every effort has been made to ensure accuracy, please be aware of potential inadvertent inaccuracies or misinterpretations.

🎯 Objective:

- Processing requests with diverse criteria.
- Returning data in an anonymized format, ensuring confidentiality and integrity.

📄 For an in-depth look into the project, look into the document: 'Financial Document Retrieval API'.

## Running it

Requires the .NET 10 SDK. Run `dotnet run --project FinancialDocumentApi`.

AutoMapper 15+ is commercially licensed. Without a key it logs a warning, which is fine for development. For production, set the key through configuration, for example `dotnet user-secrets set "AutoMapper:LicenseKey" "<key>" --project FinancialDocumentApi` or the `AutoMapper__LicenseKey` environment variable.

---

## License

Copyright © 2024-2026 Miloš Milinkov. All rights reserved.

This project is proprietary and **not** open source. No licence is granted to use, copy, modify, deploy or distribute it. See [LICENSE](LICENSE) for the full terms. For permission requests, contact milos300399@gmail.com.

Security issues: see [SECURITY.md](SECURITY.md).
