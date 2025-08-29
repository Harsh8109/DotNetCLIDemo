# .NET Project Setup & Common Commands

This README provides a quick reference for initializing a new .NET project with Git, managing solutions, projects, and packages.

---

## .NET CLI Help Commands

- List available project templates:
  ```
  dotnet new --list
  ```
- Get help for `dotnet new`:
  ```
  dotnet new -h
  ```
- Get help for `dotnet`:
  ```
  dotnet -h
  ```

---

## Git & Project Initialization

1. **Initialize a new Git repository in a folder:**
   ```
   git init <folderName>
   cd <folderName>
   git status
   ```
2. **Generate a .gitignore file for .NET projects:**
   ```
   dotnet new gitignore
   ```

---

## Solution & Project Structure

- **Create a solution file:**
  ```
  dotnet new sln
  ```

- **Create a console app in its own folder:**
  ```
  dotnet new console -o DemoApp
  ```
  > `-o` specifies the output folder.

- **Add the console app to the solution:**
  ```
  dotnet sln add DemoApp
  ```

- **Create a class library in another folder:**
  ```
  dotnet new classlib -o DemoLib
  ```

- **Add the class library to the solution:**
  ```
  dotnet sln add DemoLib
  ```

---

## Packages & References

- **Add a NuGet package (e.g., Dapper) to a project:**  
  (Run this inside the project folder)
  ```
  dotnet add package Dapper
  ```

- **Add a project reference (from DemoApp to DemoLib):**
  ```
  dotnet add reference ../DemoLib/DemoLib.csproj
  ```

---

## Building & Running

- **Restore NuGet packages:**
  ```
  dotnet restore
  ```

- **Build the project:**
  ```
  dotnet build
  ```

- **Clean the build artifacts:**
  ```
  dotnet clean
  ```

- **Run the project:**
  ```
  dotnet run
  ```

---

## Directory Navigation

- Move up one directory:
  ```
  cd ..
  ```
- Move into a folder (e.g., DemoApp):
  ```
  cd DemoApp
  ```

---

## Notes

- Adding references: The class library does not know about your console app by default. You must reference the class library from the app using `dotnet add reference`.
- Always make sure to restore NuGet packages before building or running, especially after adding new packages or references.

---
