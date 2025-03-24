# Conjure Blocks
A block-editor web app for essence built using [blockly](https://developers.google.com/blockly)
* [Live Site](https://github.com/conjure-cp/conjure-blocks)
* [Repo](https://github.com/conjure-cp/conjure-blocks)

## Helpful blockly links

- [tutorials](https://blocklycodelabs.dev/), in particular
    - [getting started with blockly](https://blocklycodelabs.dev/codelabs/getting-started/index.html?index=..%2F..index#0)
    - [build a custom generator](https://blocklycodelabs.dev/codelabs/custom-generator/index.html?index=..%2F..index#0)

- [guides](https://developers.google.com/blockly/guides/get-started/what-is-blockly)
- [defining custom blocks](https://developers.google.com/blockly/guides/create-custom-blocks/define-blocks)
- [tree sitter grammar functions that need overloading](https://tree-sitter.github.io/tree-sitter/creating-parsers/2-the-grammar-dsl.html)

## Common Issues

* **block not defined**
    - this is likely caused by a change in block definition, so a block is stored in browser history that no longer exists.
    - to fix, comment out the load session line in serialization.js, and rerun to empty the workspace history. You can then uncomment once fixed.

## Current Features
 - Blocks to Essence generation 
 - Block data input using JSON format
 - Block output 
 - Running generated Essence on conjure using Conjure aaS
 - Download generated Essence as a .essence file

## Possible Next Steps

- Automated testing
- UX improvements
- highlight statements that cut solution space
- text to block

## Currently working on

### Automated Block Generation
 
(backtrack from [this branch](https://github.com/N-J-Martin/conjure-blocks/tree/automatedBlocks), in [new branch](https://github.com/N-J-Martin/conjure-blocks/tree/tryImportGrammar)).

Method:
- Copy tree-sitter style grammar from [here](https://github.com/conjure-cp/conjure-oxide/blob/main/crates/tree-sitter-essence/grammar.js), remove outer grammar() and import.
- Write definitions for other predefined functions from [tree-sitter](https://tree-sitter.github.io/tree-sitter/creating-parsers/2-the-grammar-dsl.html) as follows:
   - seq – formats arguments into message and arg list for block built from passed results. (main function for blocks)
   - Repeat – adds an input that only accepts blocks that output Arrays/list (for the repetition)
   - Choice – if all options are strings, then makes and block with the strings in a dropdown selection menu, otherwise gives the list of blocks that are part of the callers type. Used to determine input connection if argument of another function, otherwise is used to determine type inheritance and toolbox categories.
   - Optional – as optional, always assume yes, so just returns the argument. (possible use of mutators in future)
   - Prec – sets blocks precedence to number,
   - Prec.left and Prec.right - essentially ignored as blockly needs precedence number.

- Defined regex blocks as value blocks that only accept regex
- Implement variable category for typed variables

### Colours and Categories
 - have improved subcategory display
 - colour of blocks depend on (number of) categories
 - wrote own categories in grammar, using choice function

### TODO 
 - remove extra text/variable block
 - Reduce nesting - start by looking at mutations, and rewriting repeat to use custom list blocks, then look at changing shape for arguments at end of blocks
 - tooltip in blocks
 - provide options of (type of) blocks allowed 








