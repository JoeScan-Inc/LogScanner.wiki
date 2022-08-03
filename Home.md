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

 


 








  ## Requirements

## Building and Running