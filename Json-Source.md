This is a Source Task and allows to create an Json source work task. it's used to read information from json source (file or string) and transform it into a transient object (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page)

## Input 

Json file or string that contains a json. see below for more info about task configuration

## Output

```csharp
IEnumerable<IRow> result
```
This result represents an IEnumerable of **IRow** (for more details on Input/Output see [How to work](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/How-to-work) wiki page). The IEnumerable of IRow represents the read information from json

## How to use

Consider this json

```json
{
  "Cards": [
    {
      "IdCard": "{68BFE0B7-A62D-4EEB-990C-E426B7FEB86F}",
      "IdCardType": "{01D78DD9-612A-4E24-978C-2C21ED26603F}",
      "CardOwner": "George Best",
      "CardNumber": "123456789",
      "CardExpiryDate": "2019-08-05T10:06:36.077Z",
      "CardBalance": 0,
      "Currency": "EUR",
      "IdBankAccounts": "{939C16F4-147B-40EA-8757-8E57D0FE384B}",
      "BankAccountOwner": "George Best",
      "BankName": "Unicredit"
    },
    {
      "IdCard": "{D6D60A63-BBE7-4BED-AE83-ECBE66BA36E3}",
      "IdCardType": "{F6C33632-48FC-4AF9-9AA3-A9B68AFFBA7F}",
      "CardOwner": "Cris Paul",
      "CardNumber": "78777788888",
      "CardExpiryDate": "2019-08-05T10:06:36.077Z",
      "CardBalance": 0,
      "Currency": "EUR",
      "IdBankAccounts": "{35739379-F8F8-4DBE-B9B3-EFB8FF88C894}",
      "BankAccountOwner": "Cris Paul",
      "BankName": "Banco di Napoli"
    },
    {
      "IdCard": "{F42FD52A-A367-4E9A-96B2-EFDF74B16E61}",
      "IdCardType": "{1348A23A-C144-473A-B4AA-3B485BE67C66}",
      "CardOwner": "Alex Trest",
      "CardNumber": "999999999999999",
      "CardExpiryDate": "2019-08-05T10:06:36.077Z",
      "CardBalance": 0,
      "Currency": "EUR",
      "IdBankAccounts": "{D1607A2E-BBFB-4AE2-AE46-58F4E646DEA3}",
      "BankAccountOwner": "Alex Trest",
      "BankName": "Poste Italiane"
    }
  ],
  "Message": "string",
  "IsCompleted": true
}
```
The implementation of json source task is: 
```csharp
var flow = builder.Create("Json File")
                  .Then(task => task.Name("JsonSourceTask")
                                    .CreateJsonSource<CardList>()
                                    .FromString(json)
                                    .CollectionPropertyName("Cards")
                                    .Map(() => "IdCard", () => "Id")
                                    .Map(() => "CardOwner", () => "CardOwner")
                                    .Map(() => "CardNumber", () => "CardNumber")
                                    .Map(() => "CardExpiryDate", () => "CardExpiryDate")
                                    .Map(() => "CardBalance", () => "Balance")
                                    .Map(() => "BankName", () => "BankName")
                                    .Build())
                  .Build();
flow.Run();
```

## Configuration
This task can be configurated in several way:

#### FromFile
```csharp
IJsonSource<T> FromFile(string file);
```
you need to specify the json file path. This field is **Optional** but you need to specify a source to json if a file or string

#### FromString
```csharp
IJsonSource<T> FromString(string jsonSource);
```
you need to specify the string that contains a json. This field is **Optional** but you need to specify a source to json if a file or string

#### CollectionPropertyName
```csharp
IJsonSource<T> CollectionPropertyName(string collectionPropertyName);
```
This field specifies the root of the collection that able to group by the information. In our example is **Cards**

#### Map
```csharp
IJsonSource<T> Map(Func<string> sourceField, Func<string> destinationField);
```
This method is used to map a json field to a wished our destination field. For example 
```csharp
.Map(() => "CardBalance", () => "Balance")
```
allows to map a CardBalance in json to Balance in our structure

#### LoopBehaviour
```csharp
IJsonSource<T> LoopBehaviour(LoopSource loopSource);
```
This method allows to specify what is the behaviour of this task in a loop context (see [Loop Task](https://github.com/CodearoundHub/Codearound.FluentBatch/wiki/Loop-Task) to more info.
If the json source task is added into loop you can specify if the source of json, passed into Loop Task Result object is a Filename or string
```csharp
public enum LoopSource
{
     Filename,
     String
}
```



