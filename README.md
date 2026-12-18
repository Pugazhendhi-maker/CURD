# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Add Student</title>
</head>
<body>

    <h1>Add Student</h1>

    <form method="POST">
        {% csrf_token %}

        Name:
        <input type="text" name="name" required>
        <br><br>

        Email:
        <input type="email" name="email" required>
        <br><br>

        <button type="submit">Add Student</button>
    </form>

    <a href="/">Back to Home</a>

</body>
</html>

<html>
<head>
    <title>Edit Student</title>
</head>
<body>

    <h1>Edit Student</h1>

    <form method="POST">
        {% csrf_token %}

        Name:
        <input type="text" name="name" value="{{ student.name }}" required>
        <br><br>

        Email:
        <input type="email" name="email" value="{{ student.email }}" required>
        <br><br>

        <button type="submit">Update Student</button>
    </form>

    <a href="/">Back to Home</a>

</body>
</html>

<html>
<head>
    <title>Student Management System</title>
</head>
<body>

    <h1>Student Management System</h1>

    <h2>Student Records</h2>
    <a href="/add/">Add New Student</a>
    <br><br>

    <table border="1">
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Actions</th>
        </tr>

        {% for student in students %}
        <tr>
            <td>{{ student.id }}</td>
            <td>{{ student.name }}</td>
            <td>{{ student.email }}</td>
            <td>
                <a href="/edit/{{ student.id }}/">Edit</a> |
                <a href="/delete/{{ student.id }}/" onclick="return confirm('Delete this student?');">Delete</a>
            </td>
        </tr>
        {% endfor %}
    </table>

</body>
</html>
```



## OUTPUT
<img width="1291" height="653" alt="image" src="https://github.com/user-attachments/assets/6312c2f2-4072-4c47-acd1-090e6bad674b" />




## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


