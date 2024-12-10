# How to Set Up  

Follow these steps to integrate **FluentORM** into your project seamlessly:  

---

## 1. Database Prerequisites  

Ensure you have a working database setup and install the necessary drivers for your chosen database system.  

**FluentORM** supports the following databases:  
- PostgreSQL  
- MSSQL  
- MySQL  
- SQLite  
- Oracle  

### Example Connection String for MSSQL:  

```csharp
string connectionString = "Server=(localdb)\\MSSQLLocalDB;Database=StudentDB;Trusted_Connection=true;TrustServerCertificate=True;MultipleActiveResultSets=true";
```
## 2. Repository Creation
Create a repository class that extends the provided repository interface. This is where you'll define your logic for interacting with specific database tables.

### Example: Student Repository
```csharp
internal class StudentRepository : MsSqlFluentRepository<Student>
{
    // Add custom repository logic if required
}
```