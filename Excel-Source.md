This is a Source Task and allows to create an excel source work task. it's used to read information from excel file and transform it into a transient object (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page)

## Input 

Usually an excel file. see below for more info about task configuration

## Output

```csharp
List<IEnumerable<IRow>> result
```
This result represents a List of IEnumerable of **IRow** (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page). Each item of the list specifies an excel sheet and the IEnumerable of IRow represents the information contained into the sheet

## How to use

Consider an excel with this information

|PersonId|Name|Surname|Age|
| ------------------- | :------------------: | ------------------- | :------------------: |
|1|George|Best|23|
|2|Paul|Blend|44|

```csharp
var builder = new FlowBuilder(_logger);
var flow = builder.Create("Excel Source")
	          .Then(task => task.Name("ExcelWorkTask")
			            .CreateExcelSource()
				    .FromFile(filePath)
				    .UseHeader(true)
				    .Use(() => "PersonId")
				    .Use(() => "Name")
				    .Use(() => "Surname")
				    .Use(() => "Age")
				    .Build())
		  .Build();
flow.Run();
```

## Configuration
This task can be configurated in several way:

#### FromFile
```csharp
IExcelSource FromFile(string fileInput);
```
you need to specify the excel file path. This field is **Mandatory**

#### UseHeader
```csharp
IExcelSource UseHeader(bool usingHeader);
```
you can specify if the sheet in the excel file use an a header (for example the previous example contains an header)
This is an example of excel without Header [File Excel without Header](https://github.com/CodearoundHub/Codearound.FluentBatch/raw/master/src/CodeAround.FluentBatch.Test/Infrastructure/FileExcelWithoutHeader.xlsx), instead this is an excel with Header [File Excel with Header](https://github.com/CodearoundHub/Codearound.FluentBatch/raw/master/src/CodeAround.FluentBatch.Test/Infrastructure/FileExcelExample.xlsx). This field is **Optional**, The default value is **false**

#### Sheet
```csharp
IExcelSource Sheet(string name);
```
you can added a specific sheet to grab the information. If you don't specify anything then all sheets are considered. This field is **Optional**

#### Use
```csharp
IExcelSource Use(Func<string> columnName);
```
This method is used to specify what are the fields that should be involved into the grab mechanism. You need to put a field name (example PersonId). This field is **Mandatory** for almost one field



