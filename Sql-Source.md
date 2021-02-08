This is a Source Task and allows to create an Sql source work task. it's used to read information from database (table, query or store procedure) and transform it into a transient object (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page)

## Input 

Table, query or store procedure. see below for more info about task configuration

## Output

```csharp
IEnumerable<IRow> result
```
This result represents an IEnumerable of **IRow** (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page). The IEnumerable of IRow represents the read information from Table/query/store procedure

## How to use

The implementation of sql source task is: 
```csharp
FlowBuilder builder = new FlowBuilder(_logger);
var flow = builder.Create("SqlSourcetask")
	          .Then(task => task.CreateSqlSource()
				 .UseConnection(_sourceDatabase.Connection)
				 .FromTable("Persons", "dbo")
		  .Build())
.Build();
flow.Run();
```

## Configuration
This task can be configurated in several way:

#### FromTable
```csharp
ISqlSource FromTable(string tableName, string schema);
```
you need to specify the table and the schema name. This field is **Optional** but you need to specify a sql source (table/query/store procedure)

#### FromQuery
```csharp
ISqlSource FromQuery(string query);
```
you need to specify the query. This field is **Optional** but you need to specify a source sql source (table/query/store procedure). You can use also sql parameter into query

#### FromStoredProcedure
```csharp
ISqlSource FromStoredProcedure(string storedProc);
```
you need to specify the store procedure name. This field is **Optional** but you need to specify a source sql source (table/query/store procedure).

#### UseConnection
```csharp
ISqlSource UseConnection(IDbConnection connection);
```
This field specifies the instance of IDbConnection that is used to retrieve data. We use Dapper to retrieve data, therefore you can use each kind of database 

#### AddParamenter
```csharp
ISqlSource AddParameter(string name, object value);
```
Allow to specify a parameter used into query, for example if you use sql server and you specify this query
```sql
select * from Person where name = @name
```
you need to insert AddParameter("name", "Paul");

#### WithCommandTimeout
```csharp
ISqlSource WithCommandTimeout(int timeout);
```
Allow to specify the command timeout on sql statement




