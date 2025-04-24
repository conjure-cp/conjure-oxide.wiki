# Overview
ProTrace is a tracing module created to trace rule applications on expressions when an Essence file is parsed and rewritten by Conjure Oxide. The purpose of the module is to visualise the rules applied on the expressions, and simplify the identification of errors for debugging. The module supports multiple output formats such as **JSON** or **human** readable, along with different verbosity levels to show only what the user would like to see.

The different verbosity levels include:
* High: All rule applications.
* Medium (default): Successful rule applications.
* Low: Only errors are shown (to be implemented). 

Outputs of the trace can be saved in a json or text file (depending on the format of trace) when specified by the user, and if the file path is not given, the output will be stored in the location of the input Essence file by default.

The module also provides filtering functionalities for displaying specific rule or rule set applications.

***

# Trace type
The module is capable of tracing two types of objects: rule and model. A trace can be created using `capture_trace`, which takes a consumer and a trace type (RuleTrace or ModelTrace).
``` rust
pub fn capture_trace(consumer: &Consumer, trace: TraceType)
```
``` rust
pub enum TraceType<'a> {
    RuleTrace(RuleTrace),
    ModelTrace(&'a ModelTrace),
}
```
## Rule Trace
Rules are applied to a given expression to rewrite it into the syntax that Conjure understands. These rule applications can be traced by the module to show users what rules have been tried and successfully applied during parsing. A rule trace consists of:
* An **initial expression**
* The **name** of the rule being applied
* The **priority** of the rule being applied
* The **rule set** that the rule belongs to
* A **transformed expression** as a result of rule application
* An optional **new variable** created during the rule application
* An optional **new constraint** added to the top of the expression tree created during the rule application 
``` rust
pub struct RuleTrace {
    pub initial_expression: Expression,
    pub rule_name: String,
    pub rule_priority: u16,
    pub rule_set_name: String,
    pub transformed_expression: Option<Expression>,
    pub new_variables_str: Option<String>,
    pub top_level_str: Option<String>,
}
```
## Model Trace
Models of the problem contain expressions along with some constraints. A model trace consists of:
* An **initial model**
* A **rewritten model** after rule application
``` rust
pub struct ModelTrace {
    pub initial_model: Model,
    pub rewritten_model: Option<Model>,
}
```

# Formatter
## Human Formatter
## JSON Formatter

# Consumer
## Stdout Consumer
## File Consumer
## Both Consumer

# Rule Filters

# Capturing general messages (independent of the main tracing functionality set by)
This feature was motivated by the need for a unified interface that allows developers to capture messages—whether to stdout or a file—with the flexibility of a typical debug print statement, but with added control. 

`Deafult` messages are always printed out and additional message types can be filtered and viewed using the command-line argument `--get-info-about`, followed by the desired message `Kind`.

For example, running `--get-info-about rules` will display all the enabled rule sets, individual rules, their assigned priorities, and the sets they belong to. To improve readability, output is color-coded: error messages appear in red, while all other information is shown in green.

```rust 
pub enum Kind {
    Parser,
    Rules,
    Error,
    Solver,
    Model,
    Default,
}
fn display_message(message: String, file_path: Option<String>, kind: Kind)


```


# Tracing in integration tests 
Similar to how a `Consumer` is created in solve.rs for `cargo run solve`, a `combined_consumer` is manually constructed for each integration test, with its fields explicitly set rather than being derived from command-line arguments. This consumer is configured to log successful rule applications to two separate files—one in a human-readable format and the other in JSON. It is then passed to the `rewrite_naive` function. By establishing a uniform internal interface for tracing in both `cargo run` and `cargo test`, we were able to significantly reduce code duplication and streamline the overall tracing logic.
 
```rust 
   let combined_consumer = create_consumer(
            "file",
            VerbosityLevel::Medium,
            "both",
            Some(format!("{path}/{essence_base}.generated-rule-trace.json")),
            Some(format!("{path}/{essence_base}.generated-rule-trace.txt")),
        );
```
The rule traces is verified using the functions `read_human_rule_trace` and `read_json_rule_trace` defined in testing.rs which compare the generated trace output to the expected one. `read_json_rule_trace` ignores the `id` fields since they can change from one run to another.  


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