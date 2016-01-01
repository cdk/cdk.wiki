These pages describe the migration from one CDK version to another.

# CDK 1.4 to CDK 1.5/6

## Isotopes

A major CDK API change happened around the IsotopeFactory. Previously, this class was used to get isotope information, which it gets from an configurable XML file. This functionality is now available from the XMLIsotopeFactory class. However, to improve the speed of getting basic isotope information as well as to reduce the size of the core modules, CDK 1.6 introduces a Isotopes class, which contains information extracted from the XML file, but is available as a pure Java class. The APIs for getting isotope information is mostly the same, but the instantiation is much simpler, and also no longer requires an IChemObjectBuilder (in Groovy):

    import org.openscience.cdk.config.*;
    
    isofac = Isotopes.getInstance();
    uranium = 92;
    for (atomicNumber in 1..uranium) {
      element = isofac.getElement(atomicNumber)
    }

# CDK 1.2 to CDK 1.4

## IChemObjectBuilder

CDK 1.4 has a different way of instantiating IChemObject's:

CDK 1.2 code

    IChemObjectBuilder builder =
      DefaultChemObjectBuilder.getInstance();
    IMolecule molecule = builder.newMolecule();
    molecule.addAtom(builder.newAtom("C"));

CDK 1.4 code

    IChemObjectBuilder builder =
      DefaultChemObjectBuilder.getInstance();
    IMolecule molecule = builder.newInstance(
      IMolecule.class
    );
    molecule.addAtom(
      builder.newInstance(IAtom.class, "C")
    );