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

## Possible Next Steps

- Automated Block Generation (backtrack from [this branch](https://github.com/N-J-Martin/conjure-blocks/tree/automatedBlocks)
- Automated testing
- UX improvements

