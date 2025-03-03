<br>

# Steps:

### Add PostgreSQL Repository Key  
```bash
gpg --dearmor < ACCC4CF8.asc | sudo tee /usr/share/keyrings/pgdg-archive-keyring.gpg > /dev/null
```
This command converts and installs the PostgreSQL GPG key to secure the repository. It redirects output to suppress unnecessary display.

### Verify Key Installation  
```bash
ls -l /usr/share/keyrings/pgdg-archive-keyring.gpg
```
This command lists the key file details.  
**Expected output:**  
```
-rw-r--r-- 1 root root 3494 Mar 1 14:32 /usr/share/keyrings/pgdg-archive-keyring.gpg
```

### Inspect the Key File Packets  
```bash
gpg --list-packets /usr/share/keyrings/pgdg-archive-keyring.gpg
```
This command displays the internal packets of the key file. It verifies the integrity of the key.

### Add PostgreSQL Repository  
```bash
echo "deb [signed-by=/usr/share/keyrings/pgdg-archive-keyring.gpg] http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -sc)-pgdg main" | sudo tee /etc/apt/sources.list.d/pgdg.list
sudo apt-get update -y
```
These commands add the PostgreSQL repository to the APT sources and refresh the package list. They enable installation of the latest PostgreSQL packages.

### Install PostgreSQL Packages  
```bash
sudo apt-get install -y postgresql postgresql-client postgresql-contrib
sudo ufw allow 5432
```
These commands install PostgreSQL along with its client and contributed packages and open the PostgreSQL port. They prepare the database server for connections.

### Verify PostgreSQL Installation  
```bash
psql --version
```
This command outputs the installed PostgreSQL version.  
**Expected output example:**  
```
psql (PostgreSQL) 17.4 (Ubuntu 17.4-1.pgdg24.04+2)
```

### Check PostgreSQL Service Status  
```bash
sudo systemctl status postgresql
```
This command checks the running status of the PostgreSQL service.  
**Expected output snippet:**  
```
● postgresql.service - PostgreSQL RDBMS
   Loaded: loaded (/usr/lib/systemd/system/postgresql.service; enabled; preset: enabled)
   Active: active (exited) since Sat 2025-03-01 14:36:37 UTC; 4min 42s ago
```

### Modify PostgreSQL Authentication Configuration  
```bash
sudo nano /etc/postgresql/17/main/pg_hba.conf
```
This command opens the pg_hba.conf file in the nano editor to change authentication from `peer` to `md5`. It enforces password-based authentication.

### Reload and Restart PostgreSQL  
```bash
sudo systemctl daemon-reload
sudo systemctl restart postgresql
```
These commands reload the system manager configuration and restart PostgreSQL. They apply changes made to the configuration file.

### Create Databases and Users  
```bash
sudo -i -u postgres psql
```
Enter the PostgreSQL shell as the postgres user and execute the following SQL commands:
```sql
CREATE DATABASE project_db;
CREATE USER project_user WITH ENCRYPTED PASSWORD 'yourpassword';
GRANT ALL PRIVILEGES ON DATABASE project_db TO project_user;
ALTER ROLE project_user SET client_encoding TO 'utf8';
ALTER ROLE project_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE project_user SET timezone TO 'UTC';

```
These SQL commands create two databases and their corresponding users with specific privileges and environment settings. Exit the PostgreSQL shell by typing `\q` and then `exit`.

---
