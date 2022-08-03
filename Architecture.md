
Unlike the previous versions of JoeScan LogScanner, the current version is heavily modularized, and has clean lines of separation
between the constituent components. This is made possible through a strong focus on Dependency Injection, with Autofac as the DI 
container of choice. The source and solution structure mirrors this choice, with the emphasis on components that adhere to SOLID
principles. We can roughly separate the areas of concern:

 1. hardware adapters (Js25Adapter, Js50Adapter, ReplayAdapter) 
 1. processing engine (LogScannerEngine, SingleZoneLogAssember, MultizoneLogAssembler) - LogScannerCore
 1. user interface (LogScanner, LogScanner.Headless)