# Phase 1 – Local Infrastructure Setup

## PostgreSQL + AACT Database (Windows 11)

This document describes the exact steps followed to install PostgreSQL locally on Windows and restore the **AACT (Aggregate Analysis of ClinicalTrials.gov)** database.

---

## System Context

* OS: Windows 11 (x64)
* PostgreSQL Version: **18**
* Database Name: `aact`
* Local Superuser: `postgres`
* Custom Superuser: `rajor`

---

## Step 1 – Install PostgreSQL on Windows

1. Download PostgreSQL Windows installer (`.exe`) from the official site.
2. Run the installer.
3. During installation:

   * Set and **remember the password** for the default `postgres` superuser.
   * Keep default port (`5432`).
4. Complete installation.

### 1.1 Add PostgreSQL to System PATH

Add the PostgreSQL binaries to the system environment variables:

```
C:\Program Files\PostgreSQL\18\bin
```

This allows usage of `psql`, `createdb`, `pg_restore`, etc. from the terminal.

---

## Step 2 – Verify PostgreSQL via pgAdmin

1. Open **pgAdmin**.
2. Connect to the PostgreSQL server.
3. Enter the password set during installation.
4. Confirm the server is running and accessible.

---

## Step 3 – Create a Custom Superuser Role

To avoid using `postgres` for daily work, create a new superuser role.

### Steps in pgAdmin

1. Navigate to:

   ```
   Servers → PostgreSQL → Login/Group Roles
   ```
2. Create a new role:

   * **Role Name:** `rajor`
   * **Privileges:**

     * ✔ Superuser
     * ✔ Create DB
     * ✔ Create Role
     * ✔ Login
3. Set a password for the role.
4. Save.

At this point, you have **two superusers**:

* `postgres` (default)
* `rajor` (custom)

---

## Step 4 – Download AACT Database Dump

1. Visit the official AACT download page:
   [https://aact.ctti-clinicaltrials.org/downloads](https://aact.ctti-clinicaltrials.org/downloads)
2. Download the **PostgreSQL dump file** (`postgres.dmp`).
3. Extract the archive.
4. Place the `.dmp` file in a known directory, for example:

```
E:\My Projects\Mtech-Major\hfj96e8fbiiyt2ouqhh71ojtir75\postgres.dmp
```

---

## Step 5 – Restore AACT Database from Dump

All commands are executed from the PostgreSQL `bin` directory.

### 5.1 Open Terminal

1. Navigate to:

   ```
   C:\Program Files\PostgreSQL\18\bin
   ```
2. Right-click → **Open in Terminal** (PowerShell).

---

### 5.2 (Optional) Drop Existing AACT Database

⚠️ **Only run this if a database named `aact` already exists and you want to delete it.**

```powershell
dropdb -U postgres aact
```

* Enter the `postgres` user password when prompted.

---

### 5.3 Create a Fresh AACT Database

```powershell
createdb -U postgres aact
```

* Enter the `postgres` password when prompted.

This creates an empty database named `aact`.

---

### 5.4 Restore AACT Dump

```powershell
pg_restore -e -v -O -x -d aact --no-owner "E:\My Projects\Mtech-Major\hfj96e8fbiiyt2ouqhh71ojtir75\postgres.dmp"
```

**Flags explanation:**

* `-e` → stop on errors
* `-v` → verbose output
* `-O` → skip restoring ownership
* `-x` → skip restoring privileges
* `--no-owner` → prevents role conflicts
* `-d aact` → target database

When prompted, enter the database password.

---

## Step 6 – Verify AACT Database

1. Open **pgAdmin**.
2. Connect to the `aact` database.
3. Confirm tables exist (examples):

   * `studies`
   * `conditions`
   * `interventions`
   * `outcomes`
   * `eligibilities`
   * `facilities`

If tables are visible, the restore was successful.

---

## Current Status

✅ PostgreSQL installed
✅ AACT database restored locally
✅ Custom superuser created
✅ Database accessible via pgAdmin and CLI

This completes **Phase 1 – PostgreSQL + AACT setup**.

---

## Next Step (Upcoming)

**Phase 1 continues with:**

* Installing `pgvector`
* Verifying vector extension
* Creating AI-optimized views

We will proceed step-by-step.

---

If you want, next I’ll:

* Review this for **best-practice improvements** (minor tweaks)
* Or move straight to **installing pgvector on PostgreSQL 18 (Windows)**
