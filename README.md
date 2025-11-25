📘 Student Management System – Java OOP Project

A fully functional Student Management System implemented in Java using Inheritance, Abstract Classes, Interfaces, Polymorphism, Method Overloading & Overriding, and Collections (HashMap). This project follows proper package structure (model and service) and demonstrates clean OOP design with modular coding.

🚀 Features ✔️ Add Student Stores unique student details using a HashMap (prevents duplicate roll numbers).

✔️ Delete Student Removes record by roll number.

✔️ Search Student Returns complete details of a student.

✔️ Update Student Updates course and marks with recalculated grade.

✔️ View All Students Displays all existing records.

✔️ Method Overloading displayInfo() in Student class is overloaded.

✔️ Method Overriding displayInfo() overridden from abstract Person class.

✔️ Interface Implementation RecordActions defines CRUD operations implemented in StudentManager.

🧩 OOP Concepts Used Concept Status Inheritance ✅ Method Overloading ✅ Method Overriding ✅ Abstract Class ✅ Interface ✅ Polymorphism ✅ Encapsulation ✅ Collection Framework ✅

📂 Project Structure JavaLabAss2/ │ └── src/ ├── Main.java │ ├── model/ │ ├── Person.java │ └── Student.java │ └── service/ ├── RecordActions.java └── StudentManager.java

📝 How to Run

Compile the project javac model/.java service/.java Main.java

Run java Main

🖼 Sample Output Student Added Successfully Student Added Successfully

--- All Students --- Student Info: Roll No: 101 Name: Ankit Email: ankit@mail.com Course: B.Tech Grade: A+

Student Info: Roll No: 102 Name: Riya Email: riya@mail.com Course: M.Tech Grade: A ...

📘 Technologies Used

Java (Object Oriented Programming) Collections Framework (HashMap) VS Code Java Extensions
