You can create more easly custom task to be ready to include in your workflow.

You need to inherit the your task from **CustomWorkTaskBase**. For example

```csharp
public class InsertCustomExcelTask : CustomWorkTaskBase
{
	private IEnumerable<IRow> _rows;
	public InsertCustomExcelTask(ILogger logger, bool useTrace) 
		: base(logger, useTrace)
	{
	}

	public override void Initialize(TaskResult taskResult)
	{
		base.Initialize(taskResult);
		_rows = (IEnumerable<IRow>)taskResult.Result;
	}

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
}
```
The **Focal Points** are 3 :
1) The costructor must have 2 parameters the Instance of ILogger (that is inject from engine) and enableTrace parameter that specify if the tracer is enable (also this a inject by engine)
2) The override methods. There are 3 methods that can be ovverridden : 
 - _void Initialize(TaskResult taskResult)_ that have a **Task Result** parameter that is a result of the previous that specifed in the flow
 - _TaskResult Execute()_ that it is able to execute your custom task. This method must return an instance of task result that contains  the **Response** of this task
  - void _Finish()_ that is raised when the task is finished

Moreover, the custom work task expose a method to add a object into the task :
```csharp
ICustomWorkTask AddParameter(string name, object value)
```
You can add a name and value (any kind of object) when the task is declared into the flow.
To use this parameter inside the task, you can use a _OtherFields_ property
```csharp
protected Dictionary<string, object> OtherFields { get; set; }
```

At the end we can use the custom task in the flow calling a Create\<T\> method of the flow builder (see the example)
```csharp
  var builder = new FlowBuilder(_logger);
  var flow = builder.Create("Excel Source")
                    ...
                    .Then(task => task.Name("insert rows")
                                      .Create<InsertCustomExcelTask>()
                                      .AddParameter("MyComponentService", obj) 
                                  .Build())
                    ...
                    .Build();

  flow.Run();
```

## Task Result

The task result class is the object that represents the "Travel" on the flow. Each task received the Task result of previous task and MUST returned the own Task result. This class have 2 properties: IsCompleted that is **true** if the task is executed successfully and Result that contains the result of the task

```csharp
public class TaskResult
{
	public object Result { get; set; }

	public bool IsCompleted { get; set; }

	public TaskResult(bool isCompleted, object result)
	{
		Result = result;
		IsCompleted = isCompleted;
	}
}
```