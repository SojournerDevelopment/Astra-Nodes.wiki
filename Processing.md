The node graph provides the process() method, which starts the execution of the action chain and starts processing.

Each input line is executed quasi parallel as a separate thread and the process is querried.

In the nodes only two methods have to be considered:

`object[] Process(object[] ins, Dictionary<string, object> properties);` and `void Output(object[] processed);`

Please ignore the code 

