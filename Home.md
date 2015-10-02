# Definition of Verification Task
Similarly to the C category in SV-Comp, a verification task consists of a binary, a specification, an optional source artefact, and an optional qemu image that produces the binary using the source artefact. Each verification task has to be categorized according to CPU Architecture and format of the executable (e.g. elf).

## Properties
The definition 'init(main())' instructs to start the analysis at the main symbol, an empty 'init()' instructs to start the analysis at the standard start symbol as defined by the file format.

*Definable inputs?*

### Reachability
| Formula | Definition |
| ------- | ---------- |
| G ! call(__VERIFIER_error()) | The symbol '__VERIFIER_error()' is not called in any finite execution of the pgoram |
| G ! reach(0) | The control flow does not reach the address 0 at in any finite execution |

*Relocatble vs. non-relocatble?*
