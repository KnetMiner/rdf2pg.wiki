# Intermediate files
the rdf2graphml converter works with temporary output files, which are eventually joined to compose 
the final output, as specified by the command line `--output` option. These files are created in the 
same directory where the output file is, so this must be writeable and have enough space, which 
is about the double of the final output file.

# Gremlin and TinkerPop support
TODO?