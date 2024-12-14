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