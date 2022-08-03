# LogScanner Documentation
LogScanner is an application for creating accurate measurements of logs, using the JS-20/JS-25/JS-50 series of laser scanners manufactured by JoeScan Inc. 

## Contents

## Licensing
JoeScan LogScanner is available under the MIT license. 
## Technical Overview
LogScanner is predominantly written in C#, based on .NET Core 6. 
### Platforms
Supported platforms are based on the availability of a .NET Core Runtime. Some components are only available for Microsoft Windows, such as the operator UI and the Review Tool.  
 - Microsoft Windows 10
 - macOS
 - Linux

## Architecture and Design
Unlike the previous versions of JoeScan LogScanner, the current version is heavily modularized, and has clean lines of separation
between the constituent components. This is made possible through a strong focus on Dependency Injection, with Autofac as the DI 
container of choice. The source and solution structure mirrors this choice, with the emphasis on components that adhere to SOLID
principles. We can roughly separate the areas of concern:

 1. hardware adapters (Js25Adapter, Js50Adapter, ReplayAdapter) 
 1. processing engine (LogScannerEngine, SingleZoneLogAssember, MultizoneLogAssembler) - LogScannerCore
 1. user interface (LogScanner, LogScanner.Headless)

 The 


 

### Profile Stream
The profiles acquired by the scanheads need to be transported to the engine. We use a technology called
[TPL Dataflow](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/dataflow-task-parallel-library) - it 
is part of the Microsoft Task Parallel Library and provides a pipeline model through which our measured data flows. 
The adapter interface `IScannerAdapter` provides a single member, `AvailableProfiles`, which acts as the source of all measured 
profiles, i.e. the beginning of a stream. 
```
public BufferBlock<Profile> AvailableProfiles { get; private set; }
```
The LogScanner engine connects this stream to a pipeline of various processing (transform) and broadcast blocks. In this pipeline, 
the order of profiles is preserved, as we have the following steps:
 - a Bounding Box block transforms the profile by computing a 2-D bounding box
 - a Flights and Window filter transforms the profile by removing points that are outside of specific windows
 - a broadcast block that allows other components to 'see' the raw profile stream. The GUI uses this 'tee' in the pipeline 
  to display a live view of the data. 







  ## Requirements

## Building and Running