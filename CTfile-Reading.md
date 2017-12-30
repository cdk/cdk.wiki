WIP - jmayfield

# Quick Start

```java
final IChemObjectBuilder bldr = SilentChemObjectBuilder.getInstance();
try (InputStream    in   = new FileInputStram();
     MDLV2000Reader mdlr = new MDLV2000Reader(in)) {

  IAtomContainer mol = mdl.read(bldr.newAtomContainer());

} catch (IOException ex) {
  System.err.println("Could not read molfile: " + ex.getMessage());
}
```

* [MDLV2000Reader](http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV2000Reader.html)
* [MDLV3000Reader](http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV3000Reader.html)
* [MDLRXNV2000Reader](http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLRXNV2000Reader.html)
* [MDLRXNV3000Reader](http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLRXNV3000Reader.html)
* [IteratingSDFReader](http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/iterator/IteratingSDFReader.html)

# Valence

# Aromatic Query Bonds

The CTfile specification<sup>[[1](#references)]</sup> defines bond type **4** as an aromatic query bond for use in substructure search queries only. An aromatic bond type **can not** be used to unambiguously represent a chemical structure in full without knowledge of the hydrogen count on each atom. Since the CTfile only allows the specification of valence and not the hydrogen count we can not use bond type **4** if we want to unambiguously represent a structure in CTfiles.

*ToDo diagram explanation*

In practice, tools do use bond type **4** for structure representation, therefore the CDK will not reject the input. CTfile inputs with bond order 4 are therefore returned to the user in an inconsistent state, bond orders will be undefined and some atoms will not have a hydrogen count (null). Whilst some CTfiles using aromatic bond types can be automatically resolved this is not the case in general and it is most portable to write CTfiles in a Kekulé representation.

**ChemAxon's ``MRV_IMPLICIT_H`` Data Sgroup**

As demonstrated, safe use of aromatic bonds require a hydrogen count. Since the Ctab does not define the hydrogen count, aromatic bonds can not be used. ChemAxon's solution is to provide the ``MRV_IMPLICIT_H`` property that defines aromatic atoms with a non-zero hydrogen in a Data Sgroup (existing Ctab syntax). The Chemistry Development Kit does not currently read these data tags but may do in future.

# References

1. [CTfile Formats](http://accelrys.com/products/collaborative-science/biovia-draw/ctfile-no-fee.html)

