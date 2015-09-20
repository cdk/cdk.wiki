
#### Depict a molecule

![caffeine](http://vignette1.wikia.nocookie.net/ctr/images/5/56/Caffeine.png/revision/latest?cb=20150920110647)

```java
IChemObjectBuilder bldr   = SilentChemObjectBuilder.getInstance();
SmilesParser       smipar = new SmilesParser(bldr);

IAtomContainer mol = smipar.parseSmiles("CN1C=NC2=C1C(=O)N(C(=O)N2C)C caffeine");
mol.setProperty(CDKConstants.TITLE, "caffeine"); // title already set from input!

DepictionGenerator dptgen = new DepictionGenerator();
dptgen.withSize(200, 250)              // px (raster) or mm (vector)
      .withMolTitle()
      .withTitleColor(Color.DARK_GRAY) // annotations are red by default
      .depict(mol)
      .writeTo("~/caffeine.png");      // svg/pdf nicer but change the size 20cm x 25cm is huge!
```

#### Highlight a substructure

![3016](http://vignette4.wikia.nocookie.net/ctr/images/4/49/3016.png/revision/latest?cb=20150920112704)

```java
String fname = "benzodiazepine.sdf";
String sma   = "c1ccc2c(c1)C(=NCCN2)c3ccccc3";

IChemObjectBuilder bldr = SilentChemObjectBuilder.getInstance();
IAtomContainer     mol  = null;

try (FileInputStream in   = new FileInputStream(fname);
     MDLV2000Reader  mdlr = new MDLV2000Reader(in)) {
    while ((mol = mdlr.read(bldr.newInstance(IAtomContainer.class))) != null)
        if (mol.getProperty(CDKConstants.TITLE).equals("3016"))
            break;            
}

AtomContainerManipulator.suppressHydrogens(mol);
Pattern ptrn = SmartsPattern.create(sma, bldr);

DepictionGenerator dptgen = new DepictionGenerator();
dptgen.withSize(200, 250)
      .withHighlight(ptrn.matchAll(mol)
                         .uniqueAtoms()
                         .toChemObjects(),
                     Color.RED)
      .depict(mol)
      .writeTo("~/3016.png");
```