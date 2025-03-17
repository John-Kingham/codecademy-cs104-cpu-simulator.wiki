Some initial high-level requirements were supplied by Codecademy. These are listed below, with some additional details to make them more specific.
# Functional Requirements
The system should:
## (F-Req1) Implement an instruction set architecture (ISA) that can process a subset of MIPS Instructions
The ISA should include the following MIPS instructions:

`ADD, ADDI, SUB, SLT, BNE, J, JAL, LW, SW, CACHE, HALT`

The system will use 8-bit registers and memory cells.
## (F-Req2) Fetch and parse instructions from an input file
The file will be a txt file.

The instructions will be in the following format (using ADDI as an example): `ADDI,R2,R2,2`

## (F-Req3) Fetch and parse initialisation values for the Memory Bus from an input file
The file will be a txt file.

The initialisation data will be in the following format: 8-bit binary data, decimal memory cell address

For example: `00000000,5`

## (F-Req4) Send CPU instructions and initial Memory Bus values to the CPU and Memory Bus, respectively
## (F-Req5) Provide console output to the user documenting the stages of input processing
This should include updates for fetch, decode, execute, memory load, cache updates, memory write-backs.
# Non-functional Requirements
## Technology Constraints
The program should:
- (NF-Req1) Be written in Python 3
- (NF-Req2) Use object oriented programming
## Service Quality Constraints
- None