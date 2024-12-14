Here's how you can structure your `samples.md` file with detailed explanations for each CRUD operation. This markdown file will provide clear code examples, explanations, and expected outputs.

```markdown
# FluentOrm CRUD Operations - Samples

This document provides examples of how to use FluentOrm for basic CRUD (Create, Read, Update, Delete) operations. The following examples demonstrate how to perform these operations in your database using FluentOrm in C#.

---

## 1. **Insert Operation**

The **Insert** operation is used to add a new record into the database. In this example, we are inserting a new `Student` record into the database, excluding the `Id` field (since it's typically auto-generated).

### Code Example:

```csharp
private static void AddStudent(string connectionString)
{
    using SqlConnection connection = new(connectionString);
    connection.Open();
    StudentRepository studentRepository = new();

    var insertQuery = studentRepository.Insert()
        .WithConnection(connection)
        .WithFields(f => f.Exclude(s => s.Id)); // Exclude the Id field for auto-generation

    var result = insertQuery.Execute(new Student
    {
        Id = 10000,  // The Id field will be ignored if auto-generated
        Name = "John Doe",
        Address = "Jordan-Amman",
    }, returnNewRecord: true); // returnNewRecord ensures you get the inserted record

    Console.WriteLine($"Student inserted with record Id: {result?.Id}");
}
```

### Explanation:

- `WithConnection(connection)` links the database connection.
- `WithFields(f => f.Exclude(s => s.Id))` tells FluentOrm to exclude the `Id` field during insertion (assuming it's auto-generated).
- `Execute()` performs the insert operation.
- `returnNewRecord: true` allows the retrieval of the new record's `Id` after insertion.

### Output:

```
Student inserted with record Id: 2008
```

---

## 2. **List Operation**

The **List** operation retrieves a list of records from the database. In this example, we fetch all students, ordered by their `Name` in ascending order.

### Code Example:

```csharp
private static void ListStudents(string connectionString)
{
    using SqlConnection connection = new(connectionString);
    connection.Open();
    StudentRepository studentRepository = new();

    var selectQuery = studentRepository.Select()
        .WithConnection(connection)
        .OrderBy(o => o.FromField(f => f.Name, OrderDirections.Ascending)); // Ordering by Name

    var students = selectQuery.Execute(); // Executes the SELECT query

    foreach (var student in students)
    {
        Console.WriteLine($"Student {student.Id}: {student.Name}, {student.Address}");
    }
}
```

### Explanation:

- `OrderBy(o => o.FromField(f => f.Name, OrderDirections.Ascending))` ensures the results are ordered by the `Name` field in ascending order.
- `Execute()` runs the query and retrieves the records.

### Output:

```
Student 2003: Ahmad Akram, Amman
Student 2004: John Doe, Amman
...
Student 1005: John Doe, Amman
```

---

## 3. **Update Operation**

The **Update** operation modifies an existing record in the database. This example updates the `Name` of a student based on their `Id`.

### Code Example:

```csharp
private static void UpdateStudent(string connectionString, int studentId, string newName)
{
    Console.WriteLine($"{DateTime.Now:HH:mm:ss fffff}: Updating Student");

    using SqlConnection connection = new(connectionString);
    connection.Open();
    StudentRepository studentRepository = new();

    var updateQuery = studentRepository.Update()
        .WithConnection(connection)
        .Where(m => m.Eq(f => f.Id, studentId)) // Identifying the student by Id
        .WithFields(m => m.ExcludeAll().FromField(f => f.Name)); // Exclude all fields except Name

    var result = updateQuery.Execute(new Student
    {
        Name = newName // Set the new name
    });

    Console.WriteLine(result > 0
        ? $"{DateTime.Now:HH:mm:ss fffff}: Student with Id {studentId} updated with new name: {newName}"
        : $"{DateTime.Now:HH:mm:ss fffff}: No student found with Id {studentId}.");
}
```

### Explanation:

- `Where(m => m.Eq(f => f.Id, studentId))` specifies the condition to identify which record to update (based on `Id`).
- `WithFields(m => m.ExcludeAll().FromField(f => f.Name))` ensures that only the `Name` field is updated.
- The `Execute()` method updates the student record and returns the number of affected rows.

### Output:

```
01:22:55 58670: Updating Student
01:22:55 93239: Student with Id 2004 updated with new name: Joe Ahmad
```

---

## 4. **Delete Operation**

The **Delete** operation removes a record from the database. This example deletes a student record based on the `Id`.

### Code Example:

```csharp
private static void DeleteStudent(string connectionString, int studentId)
{
    using SqlConnection connection = new(connectionString);
    connection.Open();
    StudentRepository studentRepository = new();

    var deleteQuery = studentRepository.Delete()
        .WithConnection(connection)
        .Where(m => m.Eq(f => f.Id, studentId)); // Deleting based on student Id

    var result = deleteQuery.Execute(); // Executes the delete operation

    Console.WriteLine(result > 0
        ? $"Student with Id {studentId} deleted."
        : $"No student found with Id {studentId}.");
}
```

### Explanation:

- `Where(m => m.Eq(f => f.Id, studentId))` specifies the condition for deleting the record by matching `Id`.
- `Execute()` performs the deletion and returns the number of affected rows.

### Output:

```
Student with Id 2005 deleted.
```

---

## Conclusion

These examples show how to use FluentOrm to perform basic CRUD operations in C#. By following these patterns, you can easily interact with your database while abstracting the complex SQL queries into simple, fluent method calls.

---

### Next Steps

- Explore advanced operations such as **Bulk Inserts**, **Transactions**, and **Complex Queries** in FluentOrm.
- For more advanced usage, refer to the [[Advanced Usage Guide](https://chatgpt.com/c/675dae14-38d4-800b-bf00-539b3ad3c8ed#)](#).

---

### How to Add This Page to Your Wiki:

1. Navigate to the **Wiki** section of your GitHub repository.
2. Create a new page and name it `samples.md`.
3. Copy and paste the above content into the new page.
4. Save the page.

This will create a clear, step-by-step guide for users to follow and understand the CRUD operations using FluentOrm.
```
