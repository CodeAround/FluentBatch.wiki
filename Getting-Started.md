## Setup

you can download the package from Nuget : [CodeAround.FluentBatch](https://www.nuget.org/packages/CodeAround.FluentBatch/) [![NuGet](https://img.shields.io/badge/nuget-v1.0.3-blue)](https://www.nuget.org/packages/CodeAround.FluentBatch/)

## How to use

This is an example to create a batch that grab data from excel and put into sql server database.

The excel has one sheet with this information

|PersonId|Name|Surname|Age|
| ------------------- | :------------------: | ------------------- | :------------------: |
|1|George|Best|23|
|2|Paul|Blend|44|

The code to implement this task is :

```csharp

  var builder = new FlowBuilder(_logger);
  var flow = builder.Create("Excel Source")
                    .Then(task => task.Name("ExcelWorkTask")
                                      .CreateExcelSource()
                                      .FromFile("[PUT_YOUR_FILE_PATH]")
                                      .UseHeader(true)
                                      .Use(() => "PersonId")
                                      .Use(() => "Name")
                                      .Use(() => "Surname")
                                      .Use(() => "Age")
                                      .Build()
                                      )
                    .Then(task => task.Name("insert rows").Create<InsertCustomExcelTask>()
                                  .Build())
                     .Then(task => task.CreateSqlDestination()
                                       .UseConnection([PUT_YOUR_CONNECTION_STRING])
                                       .Table("PersonDetail")
                                       .Schema("dbo")
                                       .Map(() => "PersonId", () => "PersonId", true)
                                       .Map(() => "Name", () => "Name", false)
                                       .Map(() => "Surname", () => "Surname", false)
                                       .Specify(() => "BirthdayDate", () => DateTime.Now)
                     .Build())
                    .Build();

  flow.Run();
```

First of all I create a FlowBuilder instance passing an instance of Microsoft.Extension.Logging then :
- Create a Excel Source Task, specifying the excel file path, if there is an header and the map of fields 
- Create a custom task called **InsertCustomExcelTask** that mark each transformed rows as to Insert

```csharp

public override TaskResult Execute()
{
    if (_rows != null && _rows.Count() > 0)
    {
        foreach (var row in _rows)
        {
            row.Operation = OperationType.Insert;
        }
    }
    return new TaskResult(true, _rows);
}

```
- Create a Sql Destination Task specifying a destination table, schema, connection string and the mapping of fields

you can found a complete code in the test called excelSource_should_retun_completed_status_with_header_in_sql_destination in the ExcelSourceTest.cs test file