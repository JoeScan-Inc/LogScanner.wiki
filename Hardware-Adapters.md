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
