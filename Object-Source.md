This is a Source Task and allows to create an object source work task. it's used to read an IEnumerable object list and transform it to the transient object. (for more info, see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page)

## Input 

IEnumerable or IEnumerable\<T\> object. see below for more info about task configuration

## Output

```csharp
IEnumerable<IRow> result
```
This result represents an IEnumerable of **IRow** (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page). IEnumerable of IRow contains the converted object source

## How to use

Consider an excel with this information

```csharp
var persons = new List<Persons>()
{
	new Persons() {
		PersonId = 25641385,
		Name = "George", 
		Surname = "Best", 
		BirthdayDate = DateTime.Now 
	},
	new Persons() {
		PersonId = 999,
		Name = "Paul",
		Surname = "Grey",
		BirthdayDate = DateTime.Now
	}
};

FlowBuilder builder = new FlowBuilder(_logger);
var flow = builder.Create("ObjectSourceTask")
		  .Then(task => task.CreateObjectSource()
                                    .From(persons)
				    .Build())
		  .Build();
flow.Run();
```

## Configuration
This task can be configurated in several way:

#### From\<T\>
```csharp
IObjectSource From<T>(IEnumerable<T> dataSource);
```
you need to IEnumerable\<T\> using generic syntax. This field is **Optional** but you need to specify a source to this task

#### From
```csharp
IObjectSource From(IEnumerable dataSource);
```
you need to IEnumerable without generic syntax. This field is **Optional** but you need to specify a source to this task
