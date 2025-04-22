# Overview
ProTrace is a tracing library created to trace rule applications on expressions when an Essence file is parsed and rewritten by Conjure Oxide. The purpose of the library is to visualise the rules applied on the expressions, and simplify the identification of errors for debugging. The library supports multiple output formats such as **JSON** or **human** readable, along with different verbosity levels to show only what the user would like to see.

The different verbosity levels include:
* High: All rule applications and errors are shown.
* Medium (default): Successful rule applications and errors are shown.
* Low: Only errors are shown.

Outputs of the trace can be saved in a json or text file (depending on the format of trace) when specified by the user, and if the file path is not given, the output will be stored in the location of the input Essence file by default.

The library also provides filtering functionalities for displaying specific rule or rule set applications.

***

# Command line arguments and flags
Enable rule tracing

    -T, --tracing

Select output location for trace result: stdout or file [default: stdout]

    -O, --trace-output <TRACE_OUTPUT>

Select verbosity level for trace [default: medium] [possible values: low, medium, high]

    --verbosity <VERBOSITY>

Select the format of the trace output: human or json [default: human]

    -F, --formatter <FORMATTER>

Optionally save traces to specific files: first for JSON, second for human format

    -f, --trace-file [<JSON_TRACE> <HUMAN_TRACE>]

Filter messages by given kind [possible values: parser, rules, error, solver, model, default]

    --get-info-about <KIND_FILTER>

Filter rule trace to only show given rule name

    --filter-rule-name <RULE_NAME_FILTER>

Filter rule trace to only show given rule name

    --filter-rule-set <RULE_SET_FILTER>