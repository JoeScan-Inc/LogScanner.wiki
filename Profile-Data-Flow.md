# TPL Dataflow
Throughout LogScanner, we extensively use a technology called
[TPL Dataflow](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/dataflow-task-parallel-library) - it 
is part of the Microsoft Task Parallel Library and provides a pipeline model through which our measured data flows. 
The processing steps are expressed as blocks. 

# Connecting Blocks

The LogScanner engine connects the stream of raw profiles from the hardware adapters to a pipeline of various processing (transform) and broadcast blocks. In this pipeline, 
the order of profiles is preserved, as we have the following steps:
 - a Bounding Box block transforms the profile by computing a 2-D bounding box
 - a Flights and Window filter transforms the profile by removing points that are outside of specific windows
 - a broadcast block that allows other components to 'see' the raw profile stream. The GUI uses this 'tee' in the pipeline 
  to display a live view of the data. 



The adapter interface `IScannerAdapter` provides a single member, `AvailableProfiles`, which acts as the source of all measured 
profiles, i.e. the beginning of a stream. 
```
public BufferBlock<Profile> AvailableProfiles { get; private set; }
```