LogScanner implements a plug-in system that vendors can utilize to execute their own (proprietary) code
in the context of the `LogScannerEngine`. 

# Extension points

Currently, only one extension point exists:
``` 
ILogModelConsumer.Consume(LogModel model);
```
In order to register, a vendor plug-in can provide one or more classes that
implement the `ILogModelConsumer` interface. If you provide more than one extension point, all types must be registered 
in the Module (see below).

# AutoFac Registration
We use AutoFac [assembly scanning](https://autofac.readthedocs.io/en/latest/register/scanning.html#scanning-for-modules) to find Modules in the vendor DLL. For your class to be found during the LogScanner
registration process, provide a module definition, like so:
```
public class VendorModule : Module
{
    protected override void Load(ContainerBuilder builder)
    {
        builder.RegisterType<SampleConsumer>().As<ILogModelConsumer>();
    }
}
```

# Assembly location

For assembly scanning to recognize the extension points, the assembly containing vendor module must be 
located in a directory named `vendor` next to the executables for JoeScan.LogScanner.

# Sample Project 

We provided a sample project, `LogScanner.VendorSample` that implements a basic version. 
Note that the project contains an MSBuild task that copies the created DLL to the `vendor` subdirectory 
mentioned above. 

# Execution 
For completed LogModels, the engine will call the `Consume` method of this implementation on 
a threadpool thread. 
The execution order of extension points is undefined and can not be relied upon. Functions registered in this fashion are 
executed by the default scheduler and must not modify objects on the UI thread. 