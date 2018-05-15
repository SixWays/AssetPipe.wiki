# Roadmap
* Rename Process[Thing]Info classes to [Thing]Processor
* Don't return a GUID from [Thing]Processor.StartProcess, just have [Thing]Processor.CancelProcess etc
* Possibly have Pipeline.Process[Things] helper functions with various overloads for simple processing without creating [Thing]Processor