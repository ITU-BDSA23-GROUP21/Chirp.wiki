Now that we use support Postgres and MSSQL, we need to create migrations for both. After applying your changes to the model, run the following script in the Chirp.Razor project to do so

`dotnet ef migrations add [MIGRATION_NAME] --project ../Chirp.Migrations -- --provider SqlServer`

`dotnet ef migrations add [MIGRATION_NAME] --project ../Chirp.PostgresMigrations-- --provider Postgres`