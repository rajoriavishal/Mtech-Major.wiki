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


# Download PG Vector and Install in AACT Databse

Install:

👉 Microsoft C++ Build Tools

Download from:
https://visualstudio.microsoft.com/visual-cpp-build-tools/

During install select:

✔️ Desktop development with C++
✔️ Windows 10/11 SDK individual component


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent 🔥 well done — you successfully installed <strong>pgvector on PostgreSQL 18 (Windows 11, EDB, 64-bit)</strong>.</p><p>You're absolutely right — Windows installation involves several moving parts.<br>So here is a <strong>clean, tested, no-confusion, production-ready step-by-step guide</strong> based exactly on what worked for you.</p><p>Save this somewhere safe.</p><hr><h1>✅ COMPLETE DOCUMENTATION</h1><h2>Installing pgvector on PostgreSQL 18 (Windows 11, EDB 64-bit)</h2><hr><h1>🧩 PREREQUISITES</h1><p>You must have:</p><ul><li><p>PostgreSQL 18 installed via EDB (64-bit)</p></li><li><p>Visual Studio <strong>C++ Build Tools</strong> installed<br>(Desktop development with C++ + Windows SDK)</p></li><li><p>Git installed</p></li></ul><hr><h1>🚀 STEP 1 — Open Correct Command Prompt</h1><p>Open:</p><pre><code>x64 Native Tools Command Prompt for VS 2022
</code></pre><p>❗ Do NOT use normal CMD<br>❗ Run as Administrator (recommended)</p><p>You should see:</p><pre><code>[vcvarsall.bat] Environment initialized for: 'x64'
</code></pre><hr><h1>🚀 STEP 2 — Clone pgvector</h1><p>Choose a proper directory (NOT System32).</p><p>Example:</p><pre><code class="language-bash">cd C:\
mkdir dev
cd dev
git clone https://github.com/pgvector/pgvector.git
cd pgvector
</code></pre><p>You should now be inside:</p><pre><code>C:\dev\pgvector
</code></pre><hr><h1>🚀 STEP 3 — Set PostgreSQL Environment Variable</h1><p>VERY IMPORTANT — must be done in every new session.</p><pre><code class="language-bash">set PGROOT=C:\Program Files\PostgreSQL\18
set PATH=%PGROOT%\bin;%PATH%
</code></pre><p>Verify:</p><pre><code class="language-bash">pg_config --version
</code></pre><p>Expected output:</p><pre><code>PostgreSQL 18.1
</code></pre><hr><h1>🚀 STEP 4 — Build pgvector</h1><pre><code class="language-bash">nmake /f Makefile.win
</code></pre><p>If successful, you’ll see compilation messages and:</p><pre><code>Creating library vector.lib and object vector.exp
</code></pre><p>No errors = good.</p><hr><h1>🚀 STEP 5 — Install pgvector into PostgreSQL</h1><pre><code class="language-bash">nmake /f Makefile.win install
</code></pre><p>This copies files into:</p><pre><code>C:\Program Files\PostgreSQL\18\lib
C:\Program Files\PostgreSQL\18\share\extension
</code></pre><p>If PGROOT is not set, you will get:</p><pre><code>fatal error U1050: PGROOT is not set
</code></pre><p>Fix: run the <code inline="">set PGROOT=...</code> command again.</p><hr><h1>🚀 STEP 6 — Restart PostgreSQL Service</h1><p>Open normal Command Prompt as Administrator:</p><pre><code class="language-bash">net stop postgresql-x64-18
net start postgresql-x64-18
</code></pre><p>OR:</p><ul><li><p>Press <code inline="">Win + R</code></p></li><li><p>Type <code inline="">services.msc</code></p></li><li><p>Restart <code inline="">postgresql-x64-18</code></p></li></ul><hr><h1>🚀 STEP 7 — Enable Extension Inside Database</h1><p>Open psql:</p><pre><code class="language-bash">psql -U postgres -d aact
</code></pre><p>Now inside psql (you will see <code inline="">aact=#</code>):</p><pre><code class="language-sql">CREATE EXTENSION vector;
</code></pre><p>Verify:</p><pre><code class="language-sql">\dx
</code></pre><p>You should see:</p><pre><code>vector | 0.8.x | public | vector data type and ivfflat/hnsw access methods
</code></pre><p>✔️ Installation complete.</p><hr><h1>🧪 OPTIONAL TEST</h1><pre><code class="language-sql">CREATE TABLE test_vectors (
    id bigserial PRIMARY KEY,
    embedding vector(3)
);

INSERT INTO test_vectors (embedding)
VALUES ('[1,2,3]');

SELECT * FROM test_vectors;
</code></pre><hr><h1>⚠️ COMMON MISTAKES (That You Experienced 😄)</h1>
Problem | Cause | Fix
-- | -- | --
Makefile.win not found | Not in pgvector folder | cd pgvector
PGROOT is not set | New terminal session | set PGROOT=...
'CREATE' is not recognized | Ran SQL in Windows CMD | Run inside psql
extension "vector" is not available | Didn't run install | nmake install

<hr><h1>🔁 WHEN YOU NEED TO REINSTALL LATER</h1><p>Just repeat:</p><pre><code>1. Open x64 Native Tools prompt
2. cd pgvector
3. set PGROOT=...
4. nmake /f Makefile.win
5. nmake /f Makefile.win install
6. Restart service
7. CREATE EXTENSION vector;
</code></pre><p>That’s it.</p><hr><h1>💡 PRO TIP (Make It Easier Next Time)</h1><p>You can permanently set PGROOT:</p><ol><li><p>Windows → Search "Environment Variables"</p></li><li><p>Add new System Variable:</p><ul><li><p>Name: <code inline="">PGROOT</code></p></li><li><p>Value: <code inline="">C:\Program Files\PostgreSQL\18</code></p></li></ul></li><li><p>Add <code inline="">%PGROOT%\bin</code> to PATH</p></li></ol><p>Then you won’t need to <code inline="">set PGROOT</code> every time.</p><hr><h1>🏁 Final Status</h1><p>You now have:</p><ul><li><p>PostgreSQL 18 ✔️</p></li><li><p>pgvector compiled natively ✔️</p></li><li><p>Proper Windows build toolchain ✔️</p></li></ul><p>That is not beginner-level anymore 😄<br>You handled a real extension build process.</p><hr><p>If you want next:</p><ul><li><p>How to create IVFFlat index</p></li><li><p>How to create HNSW index</p></li><li><p>How to optimize vector search</p></li><li><p>How to integrate with OpenAI embeddings</p></li></ul><p>I’ll guide you properly 🔨🤖🔧</p><hr><p><strong>Confidence Level: 100%</strong><br>This is exactly the working Windows 11 + PostgreSQL 18 flow.</p></body></html><!--EndFragment-->
</body>
</html>