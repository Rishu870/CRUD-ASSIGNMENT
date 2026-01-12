# CRUD-ASSIGNMENT
CRUD ANALYSISI AND PIPELINE
QUERY 
CREATE DATABASE contacts_manag;
USE contacts_manag;
CREATE TABLE contacts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    email VARCHAR(200) NOT NULL UNIQUE,
    phone VARCHAR(25) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO contacts (name, email, phone)
VALUES ('Rishu Raj', 'rishu@gmail.com', '9876543210');

SELECT * FROM contacts;   #READ  View All Contacts
SELECT * FROM contacts    #Read details of a single contact
WHERE id = 1;
UPDATE contacts           #UPDATE
SET name = 'Rishu Kumar',
    phone = '9999999999',
    updated_at = CURRENT_TIMESTAMP
WHERE id = 1;

DELETE FROM contacts    #DELETE
WHERE id = 1;

ALTER TABLE contacts                         #Add Soft Delete Column
ADD COLUMN is_deleted BOOLEAN DEFAULT FALSE;
UPDATE contacts         #Perform Soft Delete
SET is_deleted = TRUE
WHERE id = 2;
SELECT * FROM contacts   #Fetch Only Active Contacts
WHERE is_deleted = FALSE;

SELECT * FROM contacts
WHERE LENGTH(phone) < 10;
SELECT * FROM contacts    #Search by Name filter
WHERE name LIKE '%Rishu%';   
SELECT * FROM contacts    #search by EMAIL
WHERE email LIKE '%gmail%';
SELECT * FROM contacts    #Sorting
ORDER BY name ASC;
SELECT * FROM contacts
ORDER BY email DESC;
SELECT * FROM contacts    #Pagination
LIMIT 5 OFFSET 0;
INSERT INTO contacts (name, email, phone)   #Test 1 Duplicate Email  #Email already exist
VALUES ('Test User', 'rishu@gmail.com', '8888888888');
INSERT INTO contacts (email, phone)    #why Missing Required Field  #NOT NULL constraint failed
VALUES ('test@gmail.com', '9999999999');
INSERT INTO contacts (name, email, phone)
VALUES ('Amit', 'amit@gmail.com', '7777777777');   #Test 3 Valid Insert  #Data inserted successfully

 #I implemented complete CRUD operations using SQL with proper constraints, validation, error handling, soft delete logic, search, sorting, and pagination as per the given assignmen


