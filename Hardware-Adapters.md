We use [Autofac Modules](https://autofac.readthedocs.io/en/latest/configuration/modules.html#modules) 
extensively to keep a clean configuration. If you're unfamiliar with how Dependency Injection in Autofac works, it is highly
recommended to read the (very good) [documentation](https://autofac.readthedocs.io/en/latest/).

The main LogScanner Engine is de-coupled from the source of profile data, i.e. the actual scan heads. 
The profile data stream is fed into the engine via adapter modules. 

In order to build LogScanner for your specific hardware, 
 the DI Container (Autofac) must be 
 instructed to use a specific module for resolving the ```IScannerAdapter``` service. This is done in the ```ConfigureContainer```
 method for the application:

     builder.RegisterModule<ReplayModule>();
     builder.RegisterModule<Js25Module>();
     builder.RegisterModule<Js50Module>();

Several adapter modules are provided:

 - `JS25Adapter` (works with JS20/25 series scanheads), based on JCamNet for scanner communication
 - `JS50Adapter` (works with JS50-WX and JS50-WSC), based on Pinchot API v13.1
 - `ReplayAdapter`  plays back previously recorded data for offline testing and debugging


 Each adapter is introduced to LogScanner via an Autofac module. For example, the Js25 project contains the following
 module definition in ```JoeScan.LogScanner.Js25/Js25Module.cs```:

    public  class Js25Module : Module
    {
        protected override void Load(ContainerBuilder builder)
        {
            builder.RegisterType<Js25Adapter>().As<IScannerAdapter>();
            // ...
        }
    }
 When the ```LogScannerEngine``` is built up as part of application start-up, the Autofac DI container looks for any classes that
 were registered to provide a ```IScannerAdapter``` service. It instantiates the service and injects it into the ```LogScannerEngine```.
 The engine only interacts with the scanners via this interface that the adapter exposes and knows nothing of the underlying 
 hardware. 
### Adapter Configuration
 Each adapter is free to choose what configuration mechanism to use. The adapter configuration is where you store things
 like Cable IDs (for the JS-20/25 series) or scanhead serial numbers (for the JS-50 series), phasing, laser exposure parameters etc.

 For example, the ```Js25Adapter``` uses an INI file, largely based on older versions of the software: 
    
    [ScanThread]
	    InternalProfileQueueLength = 10
	    BaseAddress = 192.168.0.1
	    EncoderUpdateIncrement = 1000
	    MaxRequestedProfileCount = 4
	    CableIdList = 0,1,2
	    ParamFile = '..\..\config\param.dat'
	    SyncMode = PulseSyncMode
	    Pulseinterval = 5000 # in microseconds, between 200 and 5,000,000 for JS-20/25


It is completely up to the developer to devise a mechanism to store the configuration. There is one specific aspect that needs
some explanation, though: The following line 

    builder.Register(c => new IniConfigSource("Js25Adapter.ini")).Keyed<IConfigSource>("Js25Adapter.ini").SingleInstance();

is needed to tell the DI container how to resolve the constructor parameters for ```Js25Adapter```. Within LogScanner, we user
```IConfigSource``` in many places as a generic mechanism to access data in an INI file. The DI Container needs to know which
INI file goes with which module. We use [Named and Keyed Services](https://autofac.readthedocs.io/en/latest/advanced/keyed-services.html#named-and-keyed-services) 
to tell Autofac which specific service to instantiate for a given constructor:
    
    public Js25Adapter([KeyFilter("Js25Adapter.ini")] IConfigSource config, ILogger? logger = null)
    {
        //...
    }

This causes Autofac to instantiate a new `IConfigSource` with the correct argument for the `Js25Adapter`. The alternative would 
be to implement a specific subclass for the adapter configuration.

The ```Js50Adapter``` uses a JSON file format. 

### Adapter Logging
LogScanner uses [NLog](https://nlog-project.org/) for low-level logging. The adapters are free to choose their own logging 
mechanism if desired, but can participate in the logging that the LogScanner engine provides. By including an ```ILogger``` 
argument in your constructor, the Engine's logger is automatically injected. 