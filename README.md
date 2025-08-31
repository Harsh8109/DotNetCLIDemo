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

## Publishing .NET Applications

To publish your .NET application, you can use the following command:

```bash
dotnet publish -p:PublishSingleFile=true -r win-x64 --self-contained false
```

### Explanation:

- `-p:PublishSingleFile=true`  
  Publishes the application as a single executable file.

- `-r win-x64`  
  Specifies the target runtime. In this example, it will build for Windows 64-bit systems.

- `--self-contained false`  
  Publishes the app as framework-dependent, which means the target machine *must* have the .NET runtime installed for the app to run.

#### Self-Contained vs Framework-Dependent

- **Framework-Dependent (`--self-contained false`):**  
  The published app does *not* include the .NET runtime. Only your application files are published. Requires the .NET runtime to be installed on the target machine.

- **Self-Contained (`--self-contained true`):**  
  The published app *includes* everything needed to run (your app plus the .NET runtime), so it can run on machines without .NET installed. The result is a larger, standalone .exe file.

### Debug Symbols (.pdb files)

- `.pdb` files are generated during build/publish and contain debug symbols.
- These help with debugging and allow you to attach a debugger (even in production), but are *not required* for running the application.

---

**Tip:**  
If you want your app to run on any computer regardless of whether .NET is installed, use `--self-contained true`. If you prefer a smaller publish size and know the target system has .NET installed, stick with `--self-contained false`.


## Notes

- Adding references: The class library does not know about your console app by default. You must reference the class library from the app using `dotnet add reference`.
- Always make sure to restore NuGet packages before building or running, especially after adding new packages or references.

---
