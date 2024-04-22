# COMPUTER BASED TEST PROGRAM WITH PYTHON

This Python program serves as a comprehensive system for managing student admissions and testing processes, leveraging MySQL as the backend database.

### Database Connection: 
The program establishes a connection to a MySQL database named "mydatabase" using the mysql.connector module. This connection facilitates storing and retrieving student data.

### Registration (reg()):
This function enables students to register by inputting personal details such as their first name, last name, gender, address, state of origin, and course of study. It generates a unique matriculation number for each student, ensuring that it falls within a specified range. Students are prompted to create a password and confirm it and the program validates the password to ensure it matches the confirmation before proceeding. Upon successful registration, student details, including the generated matriculation number, are stored in the database for future reference.

### Data Retrieval (relist()):
This function retrieves all student details from the database and organizes them into a list of tuples. The retrieved data can be used for various purposes within the program, such as verifying login credentials or displaying information to users.

### Login (login()):
Registered students can log in to the system by providing their matriculation number and password. The program verifies the provided credentials against the stored data in the database to authenticate the user. If the login credentials are valid, the user is granted access to the system's functionalities; otherwise, they are prompted to try again.

### Main Menu (start()):
Upon launching the program, users are presented with a main menu offering options for registration, login, or exiting the program. This menu serves as the entry point for users to access the system's features based on their requirements.

### Homepage (homepage()):
After successful login, users are directed to the homepage, where they can access various features such as taking a test, checking results, or reviewing admission status. This interface provides users with intuitive options to navigate through the system's functionalities seamlessly.

### Test Conducting (test()):
Registered students can take a test consisting of multiple-choice questions. The program administers the test, evaluates student responses, and calculates scores based on correct and incorrect answers. Test scores are updated in the database, and admission status is determined based on predefined criteria.

### Result Checking (checkResult()):
Students can check their test results by accessing this functionality. The program retrieves the student's test score from the database and presents it to the user for review.

### Status Checking (checkStatus()):
This feature allows students to inquire about their admission status within the system. The program retrieves relevant admission details from the database and displays them to the user, providing clarity on their current standing. The program's main execution flow begins with the start() function, guiding users through the registration, login, and usage of various features provided by the system. By leveraging MySQL as the backend database, it ensures efficient data management and seamless user interactions throughout the admission and testing processes.
