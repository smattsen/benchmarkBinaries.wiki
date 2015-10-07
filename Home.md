The definitions below have been copied from the SV-Comp website and where adopted to executables.

# Definition of Verification Task
Similarly to the C category in SV-Comp, a verification task consists of a binary, a specification, an optional source artefact, and an optional qemu image that produces the binary using the source artefact. Each verification task has to be categorized according to CPU Architecture and format of the executable (e.g. elf).

The result of a verification run is a triple (ANSWER, WITNESS, TIME). ANSWER is one of the following outcomes:

| Answer | Interpretation |
| ------ | -------------- |
| TRUE | The specification is satisfied (i.e., there is no path that violates the specification). |
| FALSE + Witness | The specification is violated (i.e. there exists a path that violates the specification) and an error witness is produced. |
| UNKNOWN | The tool cannot decide the problem or terminates by a tool crash, time-out, or out-of-memory (i.e., the competition candidate does not succeed in computing an answer TRUE or FALSE). |

TIME is the consumed CPU time until the verifier terminates. It includes consumed CPU time of all processes that the verifier starts. If TIME is equal to or larger than the time limit, then the verifier is terminated and the ANSWER is set to timeout.

*Should timeout be treated as UNKNOWN as is SV-Comp?*

## Error WITNESS (Counterexample Paths)
If the answer is FALSE, then a counterexample path must be produced and provided as WITNESS.
This counterexample path consists of a sequence of addresses and symbols that will be evaluated in the counterexample.
The result is counted as correct only if the error-path validator successfully checked it.
the time limit for the witness validator is 10% of the verification time.

*Which error validator to use. One option seems to be QIRA*
*Specify timing constrains*

## Properties
The specification to be verified for a program "path/filename" is given either in a file with the name "path/filename.prp" or in a file "ALL.prp" in directory "path/".

The definition 'init(main())' instructs to start the analysis at the main symbol, an empty 'init()' instructs to start the analysis at the standard start symbol as defined by the file format.
The definition 'LTL(f)' specifies that formula 'f' holds at every initial state of the pgoram. The LTL operator 'G f' means that 'f' globally holds. The proposition 'reach(0)' is true if the control flow reaches the address 0.

**IMPORTANT:** Please not that participating verifiers do not need to support complicated parsing. The properties in the competition are restricted to the one form that is used below. (Simple pattern matching suffices).

*Definable inputs?*

### Reachability

`CHECK( init(), LTL(G ! reach(0)))`

| Formula | Definition |
| ------- | ---------- |
| `G ! call(__VERIFIER_error())` | The symbol '__VERIFIER_error()' is not called in any finite execution of the pgoram |
| `G ! reach(0)` | The control flow does not reach the address 0 at in any finite execution |

*Relocatble vs. non-relocatble?*

### Termination

`CHECK( init(), LTL(F end))`

| Formula | Definition |
| ------- | ---------- |
| `F end` | Every path finally reaches the end of the program. The proposition `end` is true at the end of every finite program execution. A counterexample for this property is an infinite program execution. |

*Specify counterexample to be loop?*

*How to specify used features (SSE, MMX, AVX, FPU)*
