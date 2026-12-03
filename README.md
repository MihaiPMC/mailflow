# MailFlow

MailFlow is an Angular and ASP.NET Core app for coordinating event outreach and tracking company contacts and interactions.

- `FrontEnd/` contains the Angular 20 app for events, companies, and interactions.
- `BackEnd/ApiMF/` contains the .NET 9 API and its Entity Framework Core models for PostgreSQL.

![MailFlow homepage with Events, Companies, and Interactions shortcuts](docs/home.webp)

## Run locally

1. Configure a PostgreSQL database with the existing `mf` schema. The EF Core mappings are in `BackEnd/ApiMF/Data/ApplicationDbContext.cs`. This repo does not include database migrations or a seed dump.
2. Start the API with a local connection string. Replace the illustrative values with your database settings.

   ```sh
   export ConnectionStrings__DefaultConnection='Host=localhost;Database=mailflow;Username=mailflow;Password=YOUR_LOCAL_PASSWORD'
   dotnet run --project BackEnd/ApiMF --launch-profile http
   ```

3. In a separate terminal, install frontend dependencies and start the dev server.

   ```sh
   cd FrontEnd
   npm ci
   npm start
   ```

Open [the frontend](http://localhost:4200). It uses the API at [localhost:5146](http://localhost:5146).
