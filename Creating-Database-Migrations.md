Now that we use support Postgres and MSSQL, we need to create migrations for both. After applying your changes to the model, run the following script in the Chirp.Razor project to do so

`dotnet ef migrations add [MIGRATION_NAME] --project ../Chirp.Migrations -- --provider SqlServer`

`dotnet ef migrations add [MIGRATION_NAME] --project ../Chirp.PostgresMigrations-- --provider Postgres`

Note that the tool runs through the code when creating the migrations, so to create migration for a certain provider, the code must be configured to use that provider.