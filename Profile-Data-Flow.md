# TPL Dataflow
Throughout LogScanner, we extensively use a technology called
[TPL Dataflow](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/dataflow-task-parallel-library) - it 
is part of the Microsoft Task Parallel Library and provides a pipeline model through which our measured data flows. 
The processing steps are expressed as blocks. 

# Connecting Blocks

The LogScanner engine connects the stream of raw profiles from the hardware adapter to a pipeline of various processing (transform), broadcast and action blocks. In this pipeline, 
the order of profiles is preserved, as we have the following steps:

```mermaid
graph TD;
    subgraph Adapter
    A[IScannerAdapter.AvailableProfiles<BR/><B>BufferBlock</B>];
    end

    F-.->H[UI and other subscribers]
    A-.->B
    G-.->I
   
subgraph  LogScannerEngine
subgraph RawProfilePipeline
    B[LogScannerEngine.RawDumper.DumpBlock<BR/><B>TransformBlock</B>]-->C[LogScannerEngine.UnitConverterBlock<BR/><B>TransformBlock</B>];
    C-->D[LogScannerEngine.BoundingBoxBlock<BR/><B>TransformBlock</B>];
    D-->E[LogScannerEngine.FilterBlock<BR/><B>TransformBlock</B>];
     E-->F[LogScannerEngine.RawProfilesBroadcast<BR/><B>BroadcastBlock</B>];
 F-->G[LogScannerEngine.FeedToAssembler<BR/><B>ActionBlock</B>];
end
subgraph RawLogPipeline
   I[LogAssembler<BR/><B>BufferBlock</B>]
end
end

```


