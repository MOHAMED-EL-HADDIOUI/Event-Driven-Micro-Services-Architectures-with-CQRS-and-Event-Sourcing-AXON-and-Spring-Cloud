# Runtime configuration

The Spring Boot application reads database credentials from the process environment. A plain `.env` file is not loaded automatically by Spring Boot; configure the values in your shell or IDE run configuration.

Required variables: `DB_USER` and `DB_PASSWORD`.

PowerShell example:
```powershell
$env:DB_USER = "mybank_db_app"
$env:DB_PASSWORD = "<your-database-password>"
```

Use a dedicated least-privilege database user. Do not run the application as MySQL `root` and never commit real credentials.
