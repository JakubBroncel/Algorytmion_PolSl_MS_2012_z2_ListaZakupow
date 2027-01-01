# Exact-Budget Shopping List

A university (PolSl) project for the *Języki skryptowe* course, implementing an OS-orchestrated processing pipeline on macOS.

## Overview

Given a target budget and a shopping list of products with prices and descriptions, the program determines which products to buy so that their total price matches the budget exactly.
Depending on the input data, there may be multiple valid configurations of product indices, exactly one, or none.

## Architecture and Processing Flow

The pipeline follows an OS-controlled processing model adapted from the original Windows architecture to macOS.

```
wej.txt ---> ZSH script ---> wyj.txt ---> Python reporting script ---> web report
               |
               v
      computation program
```

The five connections in the workflow are:

1. `wej.txt` -> ZSH script: picks up input data from the input directory.
2. ZSH script -> computation program: invokes the standalone executable responsible for the calculations (either an executable Python 3 script or a compiled/packaged executable, kept separate from the reporting script).
3. ZSH script -> `wyj.txt`: directs the resulting output data into the output directory.
4. `wyj.txt` -> Python reporting script: reads the processed output data for presentation.
5. Python reporting script -> web report: generates the final web-based report.

## Environment

- macOS
- ZSH
- Python 3
- Visual Studio Code 

## Project Status

This repository is under development and currently contains only the initial structure and documentation. Run instructions will be added once the ZSH script, computation program, and reporting script are implemented.
