# Playwright .NET Automation Framework

End-to-end browser test automation suite built with **C# (.NET 8)**, **Microsoft Playwright**, and **NUnit**, configured for automated CI execution via **GitHub Actions**.

---

## Architecture & Project Structure

```text
playwright_donet/
├── .github/workflows/playwright.yml   # GitHub Actions CI pipeline (.NET 8 + Chromium + TRX report artifact)
├── PlaywrightTests.sln                # Visual Studio / dotnet solution
├── PlaywrightTests.csproj             # Project dependencies (Microsoft.Playwright.NUnit, NUnit)
├── HeadedMode.runsettings             # NUnit runsettings for local headed browser debugging
└── UnitTest1.cs                       # ExampleTest NUnit test fixture (inherits PageTest)
```

---

## Test Coverage

| Test Method | Type | What It Verifies |
| :--- | :--- | :--- |
| `ExampleTest.HasTitle` | Positive | Launches Chromium, navigates to `playwright.dev`, captures `screenshot.png`, and asserts page title matches `Playwright`. |
| `ExampleTest.GetStartedLink` | Positive | Clicks the `Get started` ARIA link and verifies the `Installation` heading is visible. |

---

## Running Tests Locally

1. **Prerequisites:** [.NET 8 SDK](https://dotnet.microsoft.com/download) and PowerShell.
2. **Build and install Playwright browsers:**
   ```bash
   dotnet build
   pwsh bin/Debug/net8.0/playwright.ps1 install --with-deps
   ```
3. **Run headless (default):**
   ```bash
   dotnet test --logger "trx;LogFileName=test-results.trx"
   ```
4. **Run headed (for local visual debugging):**
   ```bash
   dotnet test --settings HeadedMode.runsettings
   ```

---

## Automated Execution & Test Reports

- **CI Pipeline:** `.github/workflows/playwright.yml` runs on every `push` and `pull_request` to `main`/`master` on `ubuntu-latest`.
- **Test Reports:** Each CI run exports NUnit/VSTest `.trx` results to `TestResults/test-results.trx` and uploads them as the **`playwright-dotnet-test-results`** workflow artifact.
