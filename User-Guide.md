## Alpha User Guide: [Download PDF](alife_alpha_user_guide.pdf)


# Getting Started

This guide covers how to build and run the A-Life simulation and its associated tools.

This guide walks any Windows user through installing PostgreSQL, creating the
`alife_sim` database, applying the project schema, and verifying that the
persistence layer builds and passes its tests.

---
## Windows PostgreSQL Setup Guide
### Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Install PostgreSQL](#2-install-postgresql)
3. [Add psql to your PATH](#3-add-psql-to-your-path)
4. [Create the database and apply the schema](#4-create-the-database-and-apply-the-schema)
5. [Set environment variables](#5-set-environment-variables)
6. [Build the persistence module](#6-build-the-persistence-module)
7. [Run the tests](#7-run-the-tests)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Prerequisites

| Tool | Minimum version | Notes |
|------|----------------|-------|
| Windows | 10 / 11 (64-bit) | |
| PostgreSQL | 14 or newer | Installed in this guide |
| CMake | 3.16 or newer | <https://cmake.org/download/> |
| Visual Studio Build Tools | 2019 or 2022 | "Desktop development with C++" workload |

> **CMake** and **Visual Studio Build Tools** are only needed if you want to
> compile and run the C++ persistence tests.  
> The database setup steps (1–5) work on their own with just PostgreSQL.

---

## 2. Install PostgreSQL

1. Open your browser and go to:  
   <https://www.postgresql.org/download/windows/>

2. Click **Download the installer** (this takes you to EDB's page).

3. Select the **latest 17.x** row (recommended), choose **Windows x86-64**, and
   download the `.exe`.

4. Run the installer as **Administrator**.  
   Accept the defaults for every screen **except** these two:

   | Screen | Recommended value |
   |--------|------------------|
   | Installation directory | `C:\Program Files\PostgreSQL\<version>` (default) |
   | Components | Keep all checked — you need **Command Line Tools** |
   | Data directory | `C:\Program Files\PostgreSQL\<version>\data` (default) |
   | Password for `postgres` | **Choose a strong password and write it down.** You will need it later. |
   | Port | `5432` (default) |
   | Locale | Default locale |

5. When the **Stack Builder** wizard appears at the end, you can click
   **Cancel** — it is not needed for this project.

6. Verify the service is running:

   ```powershell
   Get-Service postgresql*
   ```

   You should see a service with `Status = Running`.  
   If the status is `Stopped`, start it:

   ```powershell
   # Replace 17 with your installed version number
   Start-Service postgresql-x64-17
   ```

---

## 3. Add psql to your PATH

The installer does **not** add the PostgreSQL `bin` folder to your PATH
automatically. Without this step, typing `psql` in PowerShell will fail.

### Option A — Permanent via PowerShell (recommended)

Run this in PowerShell (no admin rights required — writes to your user PATH):

```powershell
# Replace 17 with your installed version number
$currentUserPath = [System.Environment]::GetEnvironmentVariable("Path", "User")
[System.Environment]::SetEnvironmentVariable("Path", "$currentUserPath;C:\Program Files\PostgreSQL\17\bin", "User")
```

**Close and re-open PowerShell** for the change to take effect.

> **Alternative (GUI):** Press **Win + S**, search for **"Edit the system environment variables"**, open it, click **Environment Variables…**, and add the path under **User variables** (not System — System requires administrator rights).

### Option B — Current session only (quick test)

```powershell
$env:Path += ";C:\Program Files\PostgreSQL\17\bin"
```

### Verify

```powershell
psql --version
```

Expected output (version number will vary):
```
psql (PostgreSQL) 17.x
```

---

## 4. Create the database and apply the schema

Open a **new PowerShell window** (or Command Prompt) and run the commands
below. When prompted for a password, enter the `postgres` password you chose
during installation.

### 4a. Create the database

```powershell
psql -U postgres -c "CREATE DATABASE alife_sim;"
```

Expected output:
```
CREATE DATABASE
```

### 4b. Apply the project schema

Run this command from the **root of the repository** (the folder that contains
`db/schema.sql`).  If you cloned to `C:\Users\you\a-life-cs461-main`, navigate
there first:

```powershell
cd C:\Users\<your-username>\OneDrive\Desktop\a-life-cs461-main
$env:PGPASSWORD = "your_postgres_password_here"
psql -U postgres -d alife_sim -f db/schema.sql
```

> **Tip:** Setting `$env:PGPASSWORD` avoids the interactive password prompt.
> Replace `your_postgres_password_here` with the password you set in Step 2.

Expected output (all lines should start with `CREATE` or `INSERT`, no
`ERROR:` lines):
```
CREATE EXTENSION
CREATE TABLE
CREATE INDEX
CREATE TABLE
CREATE INDEX
CREATE TABLE
CREATE INDEX
CREATE TABLE
CREATE INDEX
CREATE TABLE
CREATE INDEX
CREATE TABLE
INSERT 0 1
```

### 4c. Confirm the tables exist

```powershell
psql -U postgres -d alife_sim -c "\dt"
```

Expected output — you should see all six tables:
```
              List of relations
 Schema |           Name                  | Type  |  Owner
--------+---------------------------------+-------+----------
 public | auto_save_config                | table | postgres
 public | simulation_agent_states         | table | postgres
 public | simulation_environment_state    | table | postgres
 public | simulation_resource_states      | table | postgres
 public | simulation_saves                | table | postgres
 public | simulation_state_history        | table | postgres
(6 rows)
```

---

## 5. Set environment variables

The C++ code reads connection settings from environment variables so you never
have to hard-code credentials. Set them once using `setx` (permanent, applies
to all future terminals) or `$env:` (current session only).

### Permanent — using setx

```powershell
setx ALIFE_DB_HOST "localhost"
setx ALIFE_DB_PORT "5432"
setx ALIFE_DB_NAME "alife_sim"
setx ALIFE_DB_USER "postgres"
setx ALIFE_DB_PASS "your_postgres_password_here"
```

> **Security note:** `setx` stores the value in the Windows registry under
> your user account (`HKCU\Environment`).  Keep your password out of any
> script that you commit to source control.

After running `setx`, **close and re-open PowerShell** for the variables to
appear in new sessions.

### Temporary — current session only

```powershell
$env:ALIFE_DB_HOST = "localhost"
$env:ALIFE_DB_PORT = "5432"
$env:ALIFE_DB_NAME = "alife_sim"
$env:ALIFE_DB_USER = "postgres"
$env:ALIFE_DB_PASS = "your_postgres_password_here"
```

### Verify

```powershell
[System.Environment]::GetEnvironmentVariable("ALIFE_DB_NAME", "User")
```

Expected output: `alife_sim`

---

## 6. Build the persistence module

> Skip this section if you only need the database for another tool or script
> — this section is for compiling the C++ tests.

### 6a. Open the correct shell

Regular **PowerShell** works — CMake automatically detects your MSVC
installation through the Windows registry.  You do **not** need to open a
special "x64 Native Tools" prompt.

If CMake cannot find the compiler (error: `No CMAKE_CXX_COMPILER could be
found`), then open the **x64 Native Tools Command Prompt for VS 2022** from
the Start Menu and retry.

### 6b. Navigate to the repository root

```cmd
cd C:\Users\<your-username>\OneDrive\Desktop\a-life-cs461-main
```

### 6c. Configure with CMake

```cmd
cd persistence
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022" -A x64
```

If you have Visual Studio 2019, use `-G "Visual Studio 16 2019"` instead.

CMake's `FindPostgreSQL` module reads from the registry key that the EDB
installer writes (`HKEY_LOCAL_MACHINE\SOFTWARE\PostgreSQL`).  If the
configure step cannot find PostgreSQL, pass the install root explicitly:

```cmd
cmake .. -G "Visual Studio 17 2022" -A x64 ^
         -DPostgreSQL_ROOT="C:\Program Files\PostgreSQL\17"
```

Expected output (last lines):
```
-- Found PostgreSQL: C:/Program Files/PostgreSQL/17/lib/libpq.lib (found version "17.x")
-- Configuring done
-- Build files have been written to: ...
```

### 6d. Compile

```cmd
cmake --build . --config Release
```

This produces two test executables inside `build\Release\`:
- `test_persistence.exe`
- `test_auto_save.exe`

---

## 7. Run the tests

Make sure your environment variables are set (Step 5), then run both
executables from the `build\Release\` folder.

```cmd
cd Release
test_persistence.exe
```

Expected output:
```
[TEST] DBConnector connects... PASS
[TEST] SaveManager save round-trip... PASS
[TEST] SaveManager list saves... PASS
...
Tests passed: X / X
```

```cmd
test_auto_save.exe
```

Expected output:
```
[TEST] AutoSave triggers at correct interval... PASS
[TEST] AutoSave rotates old saves... PASS
...
Tests passed: X / X
```

> **All tests should report PASS with 0 failures.**  
> If any test fails, check your environment variables and confirm that the
> schema was applied successfully (Step 4c).

---

## 8. Troubleshooting

### `psql: error: connection to server ... failed: FATAL: password authentication failed`

- You entered the wrong password for the `postgres` user.
- Re-run the `psql` command and type the password you set during installation.
- If you forgot the password, see
  [Resetting a lost PostgreSQL password on Windows](https://www.postgresql.org/docs/current/auth-pg-hba-conf.html).

### `psql` is not recognized as a command

- The `bin` folder is not on your PATH.  Repeat Step 3 and make sure to open
  a **new** PowerShell window afterwards.

### `CREATE DATABASE alife_sim` fails with `database "alife_sim" already exists`

- The database already exists — this is fine.  Proceed to Step 4b.

### Schema application prints `ERROR: extension "pgcrypto" does not exist`

- The `pgcrypto` extension ships with PostgreSQL's **contrib** package.  The
  EDB installer includes contrib by default.  If you used a stripped-down
  installation, reinstall PostgreSQL and make sure **contrib** is checked.

### CMake says `Could NOT find PostgreSQL`

- Pass the install path explicitly (see Step 6c).
- Confirm PostgreSQL is installed under `C:\Program Files\PostgreSQL\`.

### `test_persistence.exe` or `test_auto_save.exe` exits with connection error

1. Make sure the PostgreSQL service is running:
   ```powershell
   Get-Service postgresql*
   ```
2. Confirm the environment variables are set in the **same terminal session**
   where you run the executables.
3. Try connecting manually to confirm credentials:
   ```powershell
   psql -U postgres -d alife_sim -c "SELECT NOW();"
   ```

### libpq.dll not found at runtime

After building, the executables need `libpq.dll` at runtime.  Either:
- Add `C:\Program Files\PostgreSQL\17\bin` to your PATH (already done in
  Step 3), **or**
- Copy `libpq.dll` from that folder into the same directory as your `.exe`:
  ```powershell
  Copy-Item "C:\Program Files\PostgreSQL\17\bin\libpq.dll" .\Release\
  ```

---

## Building

All commands are run from the project root.

```
mkdir -p build_main && cd build_main
cmake ..
make -j4
```

This produces three executables:

* `build_main/main_exe` — the main simulation
* `build_main/data_visualization/live_visualizer_tool` — real-time terminal stats dashboard
* `build_main/data_visualization/visualizer_tool` — one-shot stats snapshot

## Running the Simulation

Always run from the project root so that `db/schema.sql` resolves correctly.

```
./build_main/main_exe
```

The simulation will print environment seeding output, then run its tick loop. Auto-saves are written to the database every N ticks (configurable in `main.cpp`).

## Running the Live Visualizer

In a second terminal, also from the project root:

```
./build_main/data_visualization/live_visualizer_tool
```

Optional arguments (no brackets):

```
./build_main/data_visualization/live_visualizer_tool <poll_interval_seconds> <history_limit>
# Example: poll every 2 seconds, show last 60 ticks
./build_main/data_visualization/live_visualizer_tool 2 60
```

The live visualizer polls the database and redraws an ASCII stats dashboard in the terminal. It can be started before, during, or after the simulation runs. Press Ctrl+C to exit.

## Running Tests

Build and run the persistence test suite:

```
mkdir -p build && cd build
cmake ../persistence
make -j4
./test_persistence
./test_auto_save
```