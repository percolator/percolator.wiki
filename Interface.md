# Tab-delimited file format

Percolator accepts input in a simple Tab-delimited format where each row contains a per PSM:

`id <tab> label <tab> scannumber <tab> feature1 <tab> ... <tab> featureN <tab> peptide <tab> proteinId1 <tab> .. <tab> proteinIdM`

label is a flag set to 1 for target PSMs, and -1 for decoys, and scan number should be an integer value. If Percolator is run with --doc option the first and second feature (fourth and fifth column) should contain the retention time and difference between observed and calculated mass/charge. Example files may be downloaded here
To run Percolator on a Tab-delimited input, use the following optins:
`$ percolator -j tab-delimited -X output.xml`

where tab-delimited is a valid Tab-delimited file.
Supposing pin.xml is a valid XML file in PIN format, it is possible to use Percolator as a converter and generate Tab-delimited files from PIN files by using the following options:
`$ percolator -E pin.xml -J tab-delimited`

After a successful termination, tab-delimited will contain a valid Tab-delimited file that can be fed to Percolator through the -j described above; the file will be overwritten, or created if not already existing.