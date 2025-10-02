# PL/SQL Assignment II: Database Creation, Deletion & OEM

## Student Information

- **Name:** Ingabire Esther
- **Student ID:** 27202
- **Instructor:** Eric Maniraguha
- \*\*Course: Database development with PL/SQL

## Assignment Overview

This assignment focuses on creating and managing Pluggable Databases (PDBs) and configuring Oracle Enterprise Manager (OEM). The tasks include creating a main PDB for class work, creating and deleting a temporary PDB, and setting up OEM dashboard.

## Task Details

### Task 1: Create a New Pluggable Database (PDB)

**Objective:** Create a main PDB for storing all class work.

**Configuration:**

- **PDB Name:** `plsql_class2025db`
- **Username:** `esther_plsqlauca_27202`
- **Password:** `12345`
- **Purpose:** This account will store all class work throughout the course

**Steps:**

1. Connect to Oracle Database as SYSDBA
2. Create the pluggable database using SQL commands
3. Open the PDB and create the user account
4. Grant necessary privileges to the user

[create_1](screenshots/create_1.png)
[create_2](screenshots/create_2.png)
[create_3](screenshots/create_3.png)
[create_4](screenshots/create_4.png)

### Task 2: Create and Delete a PDB

**Objective:** Demonstrate PDB lifecycle management by creating and then deleting a temporary PDB.

**Configuration:**

- **PDB Name:** `es_to_delete_pdb_27202`
- **Purpose:** Temporary PDB for demonstration of deletion process

**Steps:**

1. Create the temporary PDB
2. Take screenshot of successful creation
3. Delete the PDB
4. Take screenshot of successful deletion
5. Verify the PDB no longer exists

[del_1](screenshots/Del_1.png)
[del_2](screenshots/Del_2.png)

### Task 3: Oracle Enterprise Manager (OEM)

**Objective:** Configure and access Oracle Enterprise Manager dashboard.

**Steps:**

1. Configure OEM if not already set up
2. Access the OEM web interface
3. Navigate to the dashboard
4. Take screenshot showing the dashboard after completing Tasks 1 & 2
5. Verify that the main PDB (`plsql_class2025db`) is visible and accessible

[part3](screenshots/part3.png)

## Screenshots Required

1. **PDB Creation:** Screenshot showing successful creation of `plsql_class2025db`
2. **PDB Deletion:** Screenshot showing successful deletion of `es_to_delete_pdb_27202`
3. **OEM Dashboard:** Screenshot of Oracle Enterprise Manager dashboard after completing all tasks

## Notes and Troubleshooting

### Common Issues and Solutions

- **Issue:** PDB creation fails due to insufficient privileges

  - **Solution:** Ensure connected as SYSDBA with proper administrative rights

- **Issue:** Cannot connect to newly created PDB

  - **Solution:** Verify PDB is in OPEN state using `ALTER PLUGGABLE DATABASE [name] OPEN`

- **Issue:** OEM not accessible

  - **Solution:** Check if Enterprise Manager service is running and firewall settings allow access

### Best Practices Applied

- Used descriptive naming conventions as specified
- Implemented proper security with user-specific accounts
- Followed Oracle recommended procedures for PDB management
- Documented all steps for reproducibility

## Submission Files

- README.md (this file)
- Screenshots folder containing:
  - create_1.png
  - create_2.png
  - create_3.png
  - create_4.png
  - Del_1.png
  - Del_2.png
  - part3.png

---

**Assignment Completed By:** Ingabire Esther (ID: 27202)
**Course:** Database development with PL/SQL
**Instructor:** Eric Maniraguha
