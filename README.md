# C# projects

Beginner and intermediate C# console projects.

## Projects

| Project | What it does | Files |
|---|---|---|
| Final GPA Calculator | Calculates a student's final GPA from course credit hours and grades | `GpaCalculator.cs`, `Calculate Final GPA Project.csproj`, write-up in `GPACalculator.pdf` |

## Running a project

Each project is a .NET 8 console app. With the [.NET 8 SDK](https://dotnet.microsoft.com/download) installed, run this from the folder that holds the project's `.csproj` file:

```
dotnet run
```

## Ideas for the next version

- Store courses in a list or a `Course` class instead of separate variables
- Use `Math.Round` for the GPA and line up the output columns
- Check for zero credit hours before dividing
