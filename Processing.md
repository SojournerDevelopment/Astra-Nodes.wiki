The node graph provides the process() method, which starts the execution of the action chain and starts processing.

Each input line is executed quasi parallel as a separate thread and the process is querried.

In the nodes only two methods have to be considered:

* `object[] Process(object[] ins, Dictionary<string, object> properties);`
* `void Output(object[] processed);`

```csharp
public object[] Process(object[] ins, Dictionary<string, object> properties)
{
  // Logic here
}
```

The first method Process takes a set of objects from its predecessor to processing and the properties given to it. With this method you have the possibility to define your own logic for processing. The results are passed to the successor in the form of an array of objects, which acts in the same way.

```csharp
public void Output(object[] processed)
{
    // Output/Display Logic here
}
```

With the help of the Output method it is possible to display the processed data again or otherwise. Attention: If this is used, please make sure to work with a dispatcher, because the execution is handled in a separate thread (not the UIThread).