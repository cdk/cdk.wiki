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

Valence is important in CTfiles as it defines the hydrogen count, and therefore the molecular formula. Valence in Ctab is defined either implicitly or explicitly. For example the following are valid and equivalent representations of a four valent carbon.

Implicit valence:
```
    0.0000    0.0000    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0
```
Explicit Valence:
```
    0.0000    0.0000    0.0000 C   0  0  0  0  0  4  0  0  0  0  0  0
```

When valence is listed explicitly there is no ambiguity, when is it implicit we use a table lookup. For most organic atoms the valence is well defined and their is no disagreement about what the valence: Carbon=4, Oxygen=2, Hydrogen=1, Chlorine=1, Fluorine=1, etc.

However for atoms with multiple valence states the tables toolkits use may differ resulting in ambiguities.

Sodium Hydride:
```
    0.0000    0.0000    0.0000 Na  0  0  0  0  0  1  0  0  0  0  0  0
```
Sodium Metal:
```
    0.0000    0.0000    0.0000 Na  0  0  0  0  0  15 0  0  0  0  0  0
```
Sodium Hydride or Sodium Metal depending on the toolkit:
```
    0.0000    0.0000    0.0000 Na  0  0  0  0  0  0  0  0  0  0  0  0
```

**MDL/Symyx/Accelrys Valence Table (pre 2014)**

<table>
 <tr>
   <td>H (1)</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td>He (0)</td>
</tr>
<tr>
   <td>Li (1)</td>
   <td>Be (2)</td>
   <td></td>
   <td>B (3)</td>
   <td>C (4)</td>
   <td>N (3,5)</td>
   <td>O (2)</td>
   <td>F (1)</td>
   <td>Ne (0)</td>
</tr>
<tr>
   <td>Na (1)</td>
   <td>Mg (2)</td>
   <td></td>
   <td>Al (3)</td>
   <td>Si (4)</td>
   <td>P (3,5)</td>
   <td>S (2,4,6)</td>
   <td>Cl (1,3,5,7)</td>
   <td>Ar (0)</td>
</tr>
<tr>
   <td>K (1)</td>
   <td>Ca (2)</td>
   <td></td>
   <td>Ga (3)</td>
   <td>Ge (4)</td>
   <td>As (3,5)</td>
   <td>Se (2,4,6)</td>
   <td>Br (1,3,5,7)</td>
   <td>Kr (0)</td>
</tr>
<tr>
   <td>Rb (1)</td>
   <td>Sr (2)</td>
   <td></td>
   <td>In (3)</td>
   <td>Sn (2,4)</td>
   <td>Sb (3,5)</td>
   <td>Te (2,4,6)</td>
   <td>I (1,3,5,7)</td>
   <td>Xe (0)</td>
</tr>
<tr>
   <td>Ca (1)</td>
   <td>Ba (2)</td>
   <td></td>
   <td>Ti (1,3)</td>
   <td>Pb (2,4)</td>
   <td>Bi (3,5)</td>
   <td>Po (2,4,6)</td>
   <td>At (1,3,5,7)</td>
   <td>Rn (0)</td>
</tr>
<tr>
   <td>Fr (1)</td>
   <td>Ra (2)</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
</tr>
</table>

**Accelrys/BIOVIA Valence Table (post 2014) <sup>[[2](#references)]</sup>**

<table>
 <tr>
   <td>H (1)</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td>He (0)</td>
</tr>
<tr>
   <td>Li</td>
   <td>Be</td>
   <td></td>
   <td>B (3)</td>
   <td>C (4)</td>
   <td>N (3)</td>
   <td>O (2)</td>
   <td>F (1)</td>
   <td>Ne (0)</td>
</tr>
<tr>
   <td>Na</td>
   <td>Mg</td>
   <td></td>
   <td>Al</td>
   <td>Si (4)</td>
   <td>P (3,5)</td>
   <td>S (2,4,6)</td>
   <td>Cl (1,3,5,7)</td>
   <td>Ar (0)</td>
</tr>
<tr>
   <td>K</td>
   <td>Ca</td>
   <td></td>
   <td>Ga</td>
   <td>Ge</td>
   <td>As (3,5)</td>
   <td>Se (2,4,6)</td>
   <td>Br (1)</td>
   <td>Kr (0)</td>
</tr>
<tr>
   <td>Rb</td>
   <td>Sr</td>
   <td></td>
   <td>In</td>
   <td>Sn</td>
   <td>Sb</td>
   <td>Te (2,4,6)</td>
   <td>I (1,3,5,7)</td>
   <td>Xe (0)</td>
</tr>
<tr>
   <td>Ca</td>
   <td>Ba</td>
   <td></td>
   <td>Ti</td>
   <td>Pb</td>
   <td>Bi</td>
   <td>Po</td>
   <td>At (1,3,5,7)</td>
   <td>Rn (0)</td>
</tr>
<tr>
   <td>Fr (1)</td>
   <td>Ra (2)</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
</tr>
</table>

# Aromatic Query Bonds

The CTfile specification<sup>[[1](#references)]</sup> defines bond type **4** as an aromatic query bond for use in substructure search queries only. An aromatic bond type **can not** be used to unambiguously represent a chemical structure in full without knowledge of the hydrogen count on each atom. Since the CTfile only allows the specification of valence and not the hydrogen count we can not use bond type **4** if we want to unambiguously represent a structure in CTfiles.

*ToDo diagram explanation*

In practice, tools do use bond type **4** for structure representation, therefore the CDK will not reject the input. CTfile inputs with bond order 4 are therefore returned to the user in an inconsistent state, bond orders will be undefined and some atoms will not have a hydrogen count (null). Whilst some CTfiles using aromatic bond types can be automatically resolved this is not the case in general and it is most portable to write CTfiles in a Kekulé representation.

**ChemAxon's ``MRV_IMPLICIT_H`` Data Sgroup**

As demonstrated, safe use of aromatic bonds require a hydrogen count. Since the Ctab does not define the hydrogen count, aromatic bonds can not be used. ChemAxon's solution is to provide the ``MRV_IMPLICIT_H`` property that defines aromatic atoms with a non-zero hydrogen in a Data Sgroup (existing Ctab syntax). The Chemistry Development Kit does not currently read these data tags but may do in future.

# References

1. [CTfile Formats](http://accelrys.com/products/collaborative-science/biovia-draw/ctfile-no-fee.html)
2. [BIOVIA Chemical Representation](http://help.accelrysonline.com/insight/2017/content/pdf_files/bioviachemicalrepresentation2017.pdf)

