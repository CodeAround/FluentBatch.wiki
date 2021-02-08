## Welcome to the Codearound.FluentBatch wiki!

The library allows to create complex batch / workflow using fluent syntax. The library is .Net Standard 2.0 and included more common work tasks like Database source and destination, text source and destination, xml source and destination, loop work task, conditional work task, Excel source, json source.

Otherwise you can implements a custom work task easly and at the end you can develop a extended module for the engine

## Description

Fluent Batch is an engine to create a batch based on fluent syntax

Main features are
- .Net Standard 2.0 (.Net core ready)
- Compatibility with all relational database (powered by [Dapper](https://www.nuget.org/packages/Dapper/))
- Create you custom work task for each kind of custom implementation
- Implements a Microsoft.Extension.Logging to allow choosing of common log library ([NLog](https://www.nuget.org/packages/Nlog/), [Serilog](https://www.nuget.org/packages/Serilog/) etc)
- Creating a extension of engine to included new type of work task
- Available +12 several work task type

## Work Task Type

The engine support 3 kind of work task
1) Source Tasks
2) Generic or Base Tasks
3) Destination Tasks

### Source Tasks
The source task contains all tasks that grab anything information and transform these to proprietary structure used in the later tasks. In few words these task represents a **Input Task** type
The default source tasks are:

- Excel Source: Allow to grab the information from a Excel file (powered by [ExcelDataReader](https://www.nuget.org/packages/ExcelDataReader/))
- Json Source: Allow to grab the information from a Json (powered by [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/))
- Object Source: Allow to grab the information from a .net object
- Sql Source: Allow to grab the information from any type of relational database (powered by [Dapper](https://www.nuget.org/packages/Dapper/))
- Text Source: Allow to grab the information from any type of Text file included csv and fixed lenght file
- Xml Source: Allow to grab the information from Xml

### Destination Tasks
The destination task contains all tasks that wirte anything of informations received in input. These are a **Output Task** type
The default destination tasks are:

- Sql Destination: Allow to persist some information in any type of relational database any type of relational database (powered by [Dapper](https://www.nuget.org/packages/Dapper/))
- Text Destination: Allow to persist some information in text file included csv and fixed lenght file
- Xml Destination: Allow to persist some information in xml file

### Generic or Base Tasks
There are a kind of tasks that are used to enrich the power of engine, in particular you can create add a loop behavior or a conditions behaviour of your flow.

the generic tasks are:

- Loop Work Task: Allow to implement a loop behavior in your workflow
- Condition Wor Task: Allow to implement a condition behavior in your workflow
- Sql Work Task: Allow to implement a common database work task to execute db command (powered by [Dapper](https://www.nuget.org/packages/Dapper/))