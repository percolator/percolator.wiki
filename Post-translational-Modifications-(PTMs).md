Percolator does not alter the peptide strings and their PTMs given in pin-tab or pin-xml format. However, the [[converters|Interface#converters]] do change the formatting of PTMs:

* `sqt2pin` and `tandem2pin` come with the command line flag `-p <PTM_string>`. An example: if Q# was used to describe pyro-glu formation (UNIMOD:28), and S* and T* was used to describe phosphorylation (UNIMOD:21), we would use the option `-p *:21:#:28`. The Unimod notation is then used in the pin formats, e.g. `A.PEPT[UNIMOD:21]ID.E`

* `sqt2pin` also allows PTM specification in the sqt file with square bracket notation, e.g. `A.PEPT[80]ID.E`, `A.PEPT[p]ID.E` or `A.PEPT[UNIMOD:21]ID.E`, which will stay unaltered by the converters.

* `msgf2pin` reads the modifications from the relevant XML tags and uses the Unimod notation in the pin formats, e.g. `A.PEPT[UNIMOD:21]ID.E`

* `tandem2pin` currently does not correctly take care of modifications specified in the relevant XML tags; support will be added in the near future ([#132](/percolator/percolator/issues/132))