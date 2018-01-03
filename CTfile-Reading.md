WIP - jmayfield

# Supported Formats

In the current version of the Chemistry Development Kit (2.1 at the time of writing) different versions of Ctab (V2000/V3000) are treated as separate formats. Therefore to read a ``.mol`` or ``.rxn`` file you either must know ahead of time what Ctab version it contains or introspect the file (e.g. using FormatFactory). Because SDfiles contain mixed input of V2000 and V3000 the SDfile readers automatically inspects the input.

Classes for reading/writing CTfiles:

<table>
  <tr>
    <th>Format</th>
    <th>Ctab Version</th>
    <th>Reader</th>
    <th>Writer</th>
  </tr>
  <tr>
    <td>molfile</td>
    <td>V2000</td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV2000Reader.html">MDLV2000Reader</a>
    </td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV2000Writer.html">MDLV2000Writer</a>
    </td>
  </tr>
  <tr>
    <td>molfile</td>
    <td>V3000</td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV3000Reader.html">MDLV3000Reader</a>
    </td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV3000Writer.html">MDLV3000Writer</a>
    </td>
  </tr>
  <tr>
    <td>rxnfile</td>
    <td>V2000</td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLRXNV2000Reader.html">MDLRXNV2000Reader</a>
    </td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLRXNWriter.html">MDLRXNWriter</a>
    </td>
  </tr>
  <tr>
    <td>rxnfile</td>
    <td>V3000</td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLRXNV3000Reader.html">MDLRXNV3000Reader</a>
    </td>
    <td />
  </tr>
  <tr>
    <td>SDfile</td>
    <td>V2000/V3000</td>
    <td><a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/iterator/IteratingSDFReader.html">IteratingSDFReader</a> or <br>
       <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/random/RandomAccessSDFReader.html">RandomAccessSDFReader</a> or <br>
<a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/MDLV2000Reader.html">MDLV2000Reader</a> or <br> <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/SDFReader.html">SDFReader</a> (not
      recommended)</td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/SDFWriter.html">SDFWriter</a>
    </td>
  </tr>
  <tr>
    <td>RDfile</td>
    <td>V2000</td>
    <td />
    <td>MDLRXNWriter - but writes an SDfile syntax and so can not be read in elsewhere</td>
  </tr>
  <tr>
    <td>RDfile</td>
    <td>V3000</td>
    <td />
    <td />
  </tr>
  <tr>
    <td>RGfile</td>
    <td>V2000</td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/RGroupQueryReader.html">RGroupQueryReader</a>
    </td>
    <td>
      <a href="http://cdk.github.io/cdk/2.1/docs/api/index.html?org/openscience/cdk/io/RGroupQueryWriter.html">RGroupQueryWriter</a>
    </td>
  </tr>
</table>

# Quick Start

The majority of molfiles 'in the wild' are V2000. You can read a V2000 molfile as follows:

```java
final IChemObjectBuilder bldr = SilentChemObjectBuilder.getInstance();
try (InputStream    in   = new FileInputStram();
     MDLV2000Reader mdlr = new MDLV2000Reader(in)) {

  IAtomContainer mol = mdl.read(bldr.newAtomContainer());

} catch (IOException ex) {
  System.err.println("Could not read molfile: " + ex.getMessage());
}
```

# Valence

Valence is important in CTfiles because the hydrogen count on each atom is not stored. The valence allows the hydrogen count (and molecular formula) to be calculated. Valence in Ctab is defined either implicitly or explicitly. For example the following are valid and equivalent representations of a four valent carbon.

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

Unfortunately the *arbiters* of the CTfile formats (currently BIOVIA) changed their default valences between toolkit versions.

**MDL/Symyx/Accelrys Valence Table (pre 2014)**

<table>
 <tr>
   <td><b>H</b><br>(1)</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td><b>He</b><br>(0)</td>
</tr>
<tr>
   <td><b>Li</b><br>(1)</td>
   <td><b>Be</b><br>(2)</td>
   <td></td>
   <td><b>B</b><br>(3)</td>
   <td><b>C</b><br>(4)</td>
   <td><b>N</b><br>(3,5)</td>
   <td><b>O</b><br>(2)</td>
   <td><b>F</b><br>(1)</td>
   <td><b>Ne</b><br>(0)</td>
</tr>
<tr>
   <td><b>Na</b><br>(1)</td>
   <td><b>Mg</b><br>(2)</td>
   <td></td>
   <td><b>Al</b><br>(3)</td>
   <td><b>Si</b><br>(4)</td>
   <td><b>P</b><br>(3,5)</td>
   <td><b>S</b><br>(2,4,6)</td>
   <td><b>Cl</b><br>(1,3,5,7)</td>
   <td><b>Ar</b><br>(0)</td>
</tr>
<tr>
   <td><b>K</b><br>(1)</td>
   <td><b>Ca</b><br>(2)</td>
   <td></td>
   <td><b>Ga</b><br>(3)</td>
   <td><b>Ge</b><br>(4)</td>
   <td><b>As</b><br>(3,5)</td>
   <td><b>Se</b><br>(2,4,6)</td>
   <td><b>Br</b><br>(1,3,5,7)</td>
   <td><b>Kr</b><br>(0)</td>
</tr>
<tr>
   <td><b>Rb</b><br>(1)</td>
   <td><b>Sr</b><br>(2)</td>
   <td></td>
   <td><b>In</b><br>(3)</td>
   <td><b>Sn</b><br>(2,4)</td>
   <td><b>Sb</b><br>(3,5)</td>
   <td><b>Te</b><br>(2,4,6)</td>
   <td><b>I</b><br>(1,3,5,7)</td>
   <td><b>Xe</b><br>(0)</td>
</tr>
<tr>
   <td><b>Ca</b><br>(1)</td>
   <td><b>Ba</b><br>(2)</td>
   <td></td>
   <td><b>Ti</b><br>(1,3)</td>
   <td><b>Pb</b><br>(2,4)</td>
   <td><b>Bi</b><br>(3,5)</td>
   <td><b>Po</b><br>(2,4,6)</td>
   <td><b>At</b><br>(1,3,5,7)</td>
   <td><b>Rn</b><br>(0)</td>
</tr>
<tr>
   <td><b>Fr</b><br>(1)</td>
   <td><b>Ra</b><br>(2)</td>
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
   <td><b>H</b><br>(1)</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td><b>He</b><br>(0)</td>
</tr>
<tr>
   <td>Li</td>
   <td>Be</td>
   <td></td>
   <td><b>B</b><br>(3)</td>
   <td><b>C</b><br>(4)</td>
   <td><b>N</b><br>(3)</td>
   <td><b>O</b><br>(2)</td>
   <td><b>F</b><br>(1)</td>
   <td><b>Ne</b><br>(0)</td>
</tr>
<tr>
   <td>Na</td>
   <td>Mg</td>
   <td></td>
   <td>Al</td>
   <td><b>Si</b><br>(4)</td>
   <td><b>P</b><br>(3,5)</td>
   <td><b>S</b><br>(2,4,6)</td>
   <td><b>Cl</b><br>(1,3,5,7)</td>
   <td><b>Ar</b><br>(0)</td>
</tr>
<tr>
   <td>K</td>
   <td>Ca</td>
   <td></td>
   <td>Ga</td>
   <td>Ge</td>
   <td><b>As</b><br>(3,5)</td>
   <td><b>Se</b><br>(2,4,6)</td>
   <td><b>Br</b><br>(1)</td>
   <td><b>Kr</b><br>(0)</td>
</tr>
<tr>
   <td>Rb</td>
   <td>Sr</td>
   <td></td>
   <td>In</td>
   <td>Sn</td>
   <td>Sb</td>
   <td><b>Te</b><br>(2,4,6)</td>
   <td><b>I</b><br>(1,3,5,7)</td>
   <td><b>Xe</b><br>(0)</td>
</tr>
<tr>
   <td>Ca</td>
   <td>Ba</td>
   <td></td>
   <td>Ti</td>
   <td>Pb</td>
   <td>Bi</td>
   <td>Po</td>
   <td><b>At</b><br>(1,3,5,7)</td>
   <td><b>Rn</b><br>(0)</td>
</tr>
<tr>
   <td>Fr</td>
   <td>Ra</td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
   <td></td>
</tr>
</table>

The Chemistry Development Kit uses the MDL Default Valences (pre 2014) - this matches Old MDL/Symyx Sketchers, OEChem, and Open Babel.

# Aromatic Query Bonds

The CTfile specification<sup>[[1](#references)]</sup> defines bond type **4** as an aromatic query bond for use in substructure search queries only. An aromatic bond type **can not** be used to unambiguously represent a chemical structure in full without knowledge of the hydrogen count on each atom. Since the CTfile only allows the specification of valence and not the hydrogen count we can not portably use bond type **4**.

Consider the following structure representation that has used aromatic bond types:

![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2nnnc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)

A valid kekulé structure can not be assigned without modifying some properties. 'Adding' one hydrogen produces acceptable inputs, but we don't know where the hydrogen goes:

<img src="http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2[nH]nnc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none">
<img src="http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2nn[nH]c12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none">
<img src="http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2n[nH]nc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none">

Since the hydrogen count is not stored is may be there are multiple hydrogens is also valid, less likely:

<img src="http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2[nH][nH][nH]c12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none">

Whilst adding hydrogens may seem acceptable it could be that the structure had a radical:

![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2[N]nnc12%20|^1:6|&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2nn[N]c12%20|^1:8|&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2n[N]nc12%20|^1:7|&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)

Assigning some charges also resolves the structure, this is least likely because charges can be specified in the Ctab:

![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2[n-]nnc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2nn[n-]c12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2n[n-]nc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
<br>
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cccc2[n-][n-][n-]c12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cc[cH-]c2nnnc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)
![](http://simolecule.com/cdkdepict/depict/bow/svg?h=30&w=50&smi=Cc1cc[cH%2B]c2nnnc12&abbr=on&hdisp=bridgehead&showtitle=false&zoom=1.6&annotate=none)


In practice, tools do use bond type **4** for structure representation, therefore the CDK will not reject the input. CTfile inputs with bond order 4 are therefore returned to the user in an inconsistent state, bond orders will be undefined and some atoms will not have a hydrogen count (null). Whilst some CTfiles using aromatic bond types can be automatically resolved this is not the case in general and it is most portable to write CTfiles in a Kekulé representation.

**ChemAxon's ``MRV_IMPLICIT_H`` Data Sgroup**

As demonstrated, safe use of aromatic bonds require a hydrogen count. Since the Ctab does not define the hydrogen count, aromatic bonds can not be used. ChemAxon's solution is to provide the ``MRV_IMPLICIT_H`` property that defines aromatic atoms with a non-zero hydrogen in a Data Sgroup (existing Ctab syntax). The Chemistry Development Kit does not currently read these data tags but may do in future.

# References

1. [CTfile Formats](http://accelrys.com/products/collaborative-science/biovia-draw/ctfile-no-fee.html)
2. [BIOVIA Chemical Representation](http://help.accelrysonline.com/insight/2017/content/pdf_files/bioviachemicalrepresentation2017.pdf)

