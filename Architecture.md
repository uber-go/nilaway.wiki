For best performance and easier maintenance, NilAway consists of multiple levels of sub-analyzers that are all 
`analysis.Analyzer`s, and they are connected by specifying dependencies (via `Requires` field) between them. Currently, the organization is as follows:

- `nilaway.Analyzer` (`nilaway.go`): top-level NilAway analyzer that simply reports the errors.
  - `accumulation.Analyzer` (`accumulation/analyzer.go`): collects the triggers from sub-analyzers, runs the inference algorithm, and _returns_ the errors for higher-level analyzers.
    - `function.Analyzer` (`assertion/function/analyzer.go`): analyzes each function and creates triggers for it.
      - `anonymousfunc.Analyzer` (`assertion/anonymousfunc/analyzer.go`): collects auxiliary information about function literals and reports to function analyzer.
      - `structfield.Analyzer` (`assertion/structfield/analyzer.go`): collects auxiliary information about struct field accesses and reports to function analyzer.
    - `affiliation.Analyzer` (`assertion/affiliation/analyzer.go`): creates triggers about interface-struct affliations.
    - `global.Analyzer` (`assertion/global/analyzer.go`): creates triggers about global variables.

All the analyzers depend on `config.Analyzer` (`config/config.go`) to retrieve configurations.

The decoupling of error generation and error reporting logic makes it possible to apply custom error reporting to fit other needs. For example, it is possible to create another top-level analyzer `nilaway-log` that depends on the accumulation analyzer, which simply retrieves the NilAway errors and logs them to a local file or database for later auditing.
