<br>
 
This guide will walk you through the necessary steps to set up the environment and run the project. Make sure to follow each step carefully.

---

### 1. Prerequisites  
Before proceeding, make sure you have the following installed:  
- Java (OpenJDK 21 or any other compatible version)  
- Maven (version 3.8.7 or later)  
- PostgreSQL (version 16 or compatible)  
- Apache Tomcat (version 9 or compatible)  
- Git for cloning repositories  
If you don’t have these installed, follow the installation guides for each tool.

---

### 2. Install PostgreSQL and Set Up Database  
We are using PostgreSQL 16 for this project. Here's how to install and set up the database.

**Install PostgreSQL:**  
```bash
sudo apt update  
sudo apt install postgresql postgresql-contrib
```

**Start PostgreSQL:**  
```bash
sudo systemctl start postgresql  
sudo systemctl enable postgresql
```

**Configure PostgreSQL:**  
Switch to the postgres user:  
```bash
sudo -u postgres psql
```

**Create the database and user:**  
```sql
CREATE DATABASE db_name;  
CREATE USER user_name WITH PASSWORD 'password';  
GRANT ALL PRIVILEGES ON DATABASE db_name TO team_u;
```

**Exit PostgreSQL:**  
```sql
\q
```

---

### 3. Clone the Project Repository  
Clone the project repository to your local machine:  
```bash
git clone <repository_url>  
cd <project_directory>
```

---

### 4. Configure Application Properties  
Modify the `application.properties` file found in `src/main/resources/` to connect to your PostgreSQL database.  
Example configuration:

```properties
# DB Configuration  
db.driver=org.postgresql.Driver  
db.url=jdbc:postgresql://localhost:5432/db_name
db.username=user_name
db.password=password

# Hibernate Configuration  
hibernate.dialect=org.hibernate.dialect.PostgreSQL92Dialect  
hibernate.show_sql=true  
entity_manager.packages.to.scan=com.softserveinc.geocitizen.entity  

# Liquibase Configuration  
driver=org.postgresql.Driver  
url=jdbc:postgresql://localhost:5432/db_name  
username=user_name  
password=password
changeLogFile=src/main/resources/liquibase/mainChangeLog.xml
```

Ensure the database credentials (user_name and db_name) match those you created earlier.

---

### 5. Build the Project with Maven  
Make sure all dependencies are in place by running Maven to build the project:  
```bash
mvn clean install
```

This command will generate a `citizen.war` file inside the `target` folder.

---

### 6. Set Up Apache Tomcat  
Download and install Apache Tomcat 9:  
```bash
sudo apt install tomcat9
```

Once installed, place the `citizen.war` file in the `/opt/tomcat9/webapps/` directory.  
Ensure the file has the correct permissions:  
```bash
sudo chmod 644 /opt/tomcat9/webapps/citizen.war  
sudo chown tomcat:tomcat /opt/tomcat9/webapps/citizen.war
```

---

### 7. Start Tomcat  
Start the Tomcat service:  
```bash
sudo systemctl start tomcat  
sudo systemctl enable tomcat
```

You can check the status of Tomcat:  
```bash
sudo systemctl status tomcat
```

---

### 8. Access the Application (via Tomcat)  
Once Tomcat has started, you should be able to access the application via your browser:  
**http://localhost:8080/citizen/**

---

### 9. Frontend Setup (npm)  
While the backend is deployed on Tomcat, the frontend requires a separate setup using npm. **Before running the frontend, you need to install its dependencies.**

1. Navigate to the `front-end` directory:
   ```bash
   cd front-end
   ```

2. Install the required npm dependencies:
   ```bash
   npm install
   ```

3. Once the installation is complete, run the frontend:
   ```bash
   npm start
   ```

Now, you will be able to access the frontend at the URL shown after running the command, typically `http://localhost:8080` or another port.

---

### 10. Troubleshooting  
- **Error 404:** If you see a 404 error, ensure that Tomcat is running and the WAR file is deployed correctly.  
- **Database Connection Issues:** Double-check your database credentials in `application.properties` and ensure PostgreSQL is running.  
- **Frontend Issues:** If the frontend is not showing correctly, make sure you completed the `npm install` step and there are no errors in the npm console.

---

### Conclusion  
This guide should help you get the project up and running. Make sure that all dependencies are installed and configured correctly. If you face any issues, refer to the troubleshooting section or contact the team.

