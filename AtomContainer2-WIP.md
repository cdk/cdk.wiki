
# Activating
``CdkUseLegacyAtomContainer``

# Performance tips


```java
IChemObject builder = SilentChemObjectBuilder.getInstance();
IAtomContainer mol = builder.newAtomContainer();
IAtom          a1  = builder.newAtom();
IAtom          a2  = builder.newAtom();
IBond          b   = builder.newBond();
b.setAtoms(new IAtom[]{a1, a2});
mol.addAtom(a1);
mol.addAtom(a2);
mol.addBond(b); // 2x O(N) insertion due to lookup to find the atoms
```

```java
IChemObject builder = SilentChemObjectBuilder.getInstance();
IAtomContainer mol = builder.newAtomContainer();
IAtom          a1  = builder.newAtom();
IAtom          a2  = builder.newAtom();
IBond          b   = builder.newBond();
mol.addAtom(a1);
mol.addAtom(a2);
b.setAtoms(new IAtom[]{mol.getAtom(0), mol.getAtom(1)});
mol.addBond(b); // O(1) insertion
```