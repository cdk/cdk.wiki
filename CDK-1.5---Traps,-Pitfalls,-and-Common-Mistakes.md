Some topics that seem to come up a lot. This page will explain how to handle with examples. 

- implicit hydrogens
- atom types
- molfile bond order 4
- hydrogen suppressing/adding, hydrogen layout
- MDLReader vs MDLV2000Reader
- SMILES general vs unique
- layout vs rendering
- Stereo in Molfile (gen2d)
- DefaultChemObjectBuilder/SilentChemObjectBuilder
- Object reuse (IFingerprinter)
- IteratingSDFReader vs Lazy MDLV2000Reader
- [Interfaces](https://github.com/cdk/cdk/wiki/CDK-1.5---Traps,-Pitfalls,-and-Common-Mistakes#interfaces)
- SDG templates

# Interfaces

Whenever possible, use the IChemObject interfaces instead of implementations thereof: use IAtom instead of Atom, etc.