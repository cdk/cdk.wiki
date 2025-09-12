These pages describe the migration from one CDK version to another.

* [CDK 2.x to CDK 3.0](https://github.com/cdk/cdk/wiki/Migration#cdk-2x-to-cdk-30)
* [CDK 2.0 to CDK 2.3](https://github.com/cdk/cdk/wiki/Migration#cdk-20-to-cdk-23)
* [CDK 1.4 to CDK 2.0](https://github.com/cdk/cdk/wiki/Migration#cdk-14-to-cdk-20)
* [CDK 1.2 to CDK 1.4](https://github.com/cdk/cdk/wiki/Migration#cdk-12-to-cdk-14)
* [CDK 1.0 to CDK 1.2](https://github.com/cdk/cdk/wiki/Migration#cdk-10-to-cdk-12)

## CDK 2.x to 3.0

- Minimum Java version is now v17

## CDK 2.0 to 2.3

#### Deprecated AllRingsFinder.setTimeout()

The time out in `AllRingsFinder` has been replaced by a treshold that reflects
the percentage of PubChem for which the algorithm finishes. Use the new
`AllRingsFinger(Treshold)` constructor, instead.

## CDK 1.4 to 2.0

This section highlights the important API changes between the CDK 1.4 and
2.0 series. Innovations of CDK 2.0 are described in [this article](https://jcheminf.biomedcentral.com/articles/10.1186/s13321-017-0220-4).

### Removed classes

Several classes have been removed in this version, for example, because they
are superceeded by other code or were considered redundant.

#### Removal of the NoNotify interface implementation

The `NoNotificationChemObjectBuilder` and the matching implementation
classes are removed. Please use the `SilentChemObjectBuilder` instead.
The same, of course, applies to all implementation classes. For example,
`NNMolecule` is removed.

#### Removal of IMolecule and IMoleculeSet

The `IMolecule` interface and all implementing classes have been
removed. They were practically identical in functionality to the
`IAtomContainer` interface, except the implication that the
`IMolecule` was for fully connected structures only. This separation
was found to be complicated, and was therefore removed. Please use the
`IAtomContainer` interface instead.

Generally, `IMolecule`, `IMoleculeSet`, `Molecule`,
and `MoleculeSet` can be replaced with the 'atomcontainer' equivalents.
Additionally, for `IMoleculeSet` you may also have to replace
use of methods like `getMoleculeCount()` with their matching `getAtomContainerCount()`.

### Renamed classes and methods

#### Rename of IteratingMDLReader to IteratingSDFReader

Strictly speaking the MDL files span a set of files and a SD file is different
from a molfile. This is reflected in the reader name change:
`IteratingMDLReader` is now called `IteratingSDFReader`.

#### CDKAtomTypeMatcher.findMatchingAtomTypes()

The method `findMatchingAtomTypes` of the `CDKAtomTypeMatcher`
gained a 's' and was previously called `findMatchingAtomType`. The new
name is more consistent, reflecting the fact that it perceives atom types
for all atoms.

### Changed behavior

Some classes and methods have the same API, but have slightly different
behavior as before. For example, the `SmilesGenerator` now requires
that all atoms have implicit hydrogen counts set. This can be done with
the `CDKHydrogenAdder`.

### Constructors that now require a builder

The advantage of the builders in the CDK is that code can be independent of
data class implementations (and we have three of them in CDK 1.6, at this
moment). Over the past years more and more code started using the approach,
but that does involve that more and more class constructors take a
`IChemObjectBuilder`. CDK 1.6 has two more constructors that now take
a builder.

#### DescriptorEngine
The `DescriptorEngine` constructor is changed to now take a
`IChemObjectBuilder` which is needed to initialize descriptor instances.

#### SMARTSQueryTool

The second constructor that now needs a `IChemObjectBuilder` is that of the
`SMARTSQueryTool`. Here it is passed on to the `SMARTSParser` which
needs it for its data structure for the matching.

#### ModelBuilder3D

The `getInstance()` method of the `ModelBuilder3D` class now also
requires a `IChemObjectBuilder`.

#### CDKAtomTypeMatcher

A significant change in the `CDKAtomTypeMatcher` behavior is that it now
returns a special 'X' atom type when no atom type could be perceived.

### Static methods that are no longer

Some previously static methods are no longer, and now require the instantiation
of the class.

#### UniversalIsomorphismTester

The `UniversalIsomorphismTester` is an example class that now needs to be
instantiated. However, the class is easy to instantiate. For example:

```groovy
butane = MoleculeFactory.makeAlkane(4);
isomorphismTester = new UniversalIsomorphismTester()
println "Is isomorphic: " +
  isomorphismTester.isIsomorph(
    butane, butane
  )
```

### IsotopeFactory

A major API change happened around the `IsotopeFactory`. Previously, this
class was used to get isotope information, which it gets from an configurable XML
file. This functionality is now available from the `XMLIsotopeFactory` class.
However, to improve the speed of getting basic isotope information as well as to
reduce the size of the core modules, CDK 1.6 introduces a `Isotopes` class,
which contains information extracted from the XML file, but is available as a pure
Java class. The APIs for getting isotope information is mostly the same, but the
instantiation is much simpler, and also no longer requires an `IChemObjectBuilder`:

```groovy
isofac = Isotopes.getInstance();
uranium = 92;
for (atomicNumber in 1..uranium) {
  element = isofac.getElement(atomicNumber)
}
```

### IFingerPrinter

The `IFingerprinter` API was changed to accomodate for two types of fingerprints:
the bit fingerprint, outlined by the `IBitFingerprint` interfaces, and
the count fingerprint, defined in the `ICountFingerprint` interface. The
`IFingerprinter` interface now defines `getRawFingerprint(IAtomContainer)`,
`getCountFingerprint(IAtomContainer)`, and `getBitFingerprint(IAtomContainer)`.
These methods returns various kind of fingerprints. For example,
`getRawFingerprint(IAtomContainer)` returns a `Map` with strings representing
the various parts of the fingerprint as well as the matching count, and it is this
map that is used as input to the `getCountFingerprint(IAtomContainer)` method,
which returns this information as a `ICountFingerprint` implementation. If the
count for each bit is not important, the `getBitFingerprint(IAtomContainer)` method
can be used, which returns a `IBitSetFingerprint` implementation.

Because the previous `Fingerprinter` interface did not include the counting of
how often a bit was set, implementing the new `getRawFingerprint(IAtomContainer)` method
will likely take some effort, but the other two methods can in many cases just wrap
other methods in the class, as shown in this example code:

```java
 public ICountFingerprint getCountFingerprint(
    IAtomContainer molecule
  ) throws CDKException {
    return new IntArrayCountFingerprint(
      getRawFingerprint(molecule)
    );
  }
  public IBitFingerprint getBitFingerprint(
    IAtomContainer molecule
  ) throws CDKException {
    return new BitSetFingerprint(
      getFingerprint(molecule)
    );
  }
}
```

### SMILESGenerator

The SMILES stack is replaced in this CDK version. This introduces a few API changes,
outlined here. The new code base is much faster and more functional that what the CDK
had before. Below are typical new `SmilesGenerator` API usage.

Generating unique SMILES is done slightly differently, but elegantly:

```groovy
generator = SmilesGenerator.unique()
smiles = generator.createSMILES(mol)
println "$smiles"
```

Because SMILES with lower case element symbols reflecting aromaticity has less
explicit information, it is not my suggestion to use. Still, I know that some of you
are keen on using it, for various sometimes logical reasons, so here goes. Previously,
you would use the `setUseAromaticityFlag(true)` method for this, but you can now
use instead:

```groovy
generator = SmilesGenerator.generic().aromatic()
smiles = generator.createSMILES(mol)
println "$smiles"
```

### Aromaticity calculations

Aromaticity is differently calculated now.

# CDK 1.2 to CDK 1.4

## IChemObjectBuilder

CDK 1.4 has a different way of instantiating IChemObject's:

CDK 1.2 code

```java
    IChemObjectBuilder builder =
      DefaultChemObjectBuilder.getInstance();
    IMolecule molecule = builder.newMolecule();
    molecule.addAtom(builder.newAtom("C"));
```

CDK 1.4 code

```java
    IChemObjectBuilder builder =
      DefaultChemObjectBuilder.getInstance();
    IMolecule molecule = builder.newInstance(
      IMolecule.class
    );
    molecule.addAtom(
      builder.newInstance(IAtom.class, "C")
    );
```

## Iterating readers

Up to CDK 1.4.7 the IIteratingChemObjectReader implementations had
a next() method that returned a IChemObject class. Depending on the
file format, this could be a IChemModel or an IAtomContainer. The
interface now uses generics, however, and the next() method now returns
an IAtomContainer or IChemModel, making casting in the user code
obsolete.

## Implicit hydrogens

A second API change lies deep in the IAtom interface. To reflect more ac-
curately the meaning of the method, the IAtomType.getHydrogenCount()
has been renamed to IAtomType.getImplicitHydrogenCount(), and likewise
the setter methods. The 1.2 code:

```java
carbon.setHydrogenCount(4);
```

has to be updated to:

```java
carbon.setImplicitHydrogenCount(4);
```

In both versions the count reflected the number of implicit hydrogens. The
getHydrogenCount() suggested, however, to return the number of all hydrogens 
attached to that atom, that is, the sum of implicit and explicit hydrogens.

# CDK 1.0 to CDK 1.2

## MFAnalyser

Version 1.2 removed the MFAnalyser class in favor of a more elaborate
framework to handle molecular formulas.