# ArterialJournal.App

MAUI head. Android-only in MVP.

The actual `MauiProgram.CreateMauiApp`, `App.xaml`, pages, and `Platforms/Android/`
scaffolding will be added in F4.x as UI tasks land. This folder currently
contains only the project stub so the solution loads and the other libraries
can be referenced.

To build this project locally:

```sh
dotnet workload install maui
dotnet build src/ArterialJournal.App/ArterialJournal.App.csproj
```
