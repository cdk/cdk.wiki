These pages describe the migration from one CDK version to another.

# CDK 1.4 to CDK 1.5

# CDK 1.2 to CDK 1.4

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
