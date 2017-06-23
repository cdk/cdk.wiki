
# Gotchas

* Use interfaces rather than concrete types
* Use object and not reference equality for atoms and bonds - ``if (atom.equals(other))`` not ``if (atom == other)``
* Deref custom atom implementations
* Avoid cloning
* Avoid mixing implementations
* Add atoms before bonds
* Modifying original bonds after adding to a container

# Activating

The new implementation can be (de)activated with the environment/system variable ``CdkUseLegacyAtomContainer``. To start with the value with be true for backwards compatible and then switch to false.

Default values currently schedule:
* 2.1 ``CdkUseLegacyAtomContainer=1``
* 2.2 ``CdkUseLegacyAtomContainer=0``
* 2.x ...
* 3.x (original AtomContainer removed)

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

# To test

bond.setAtom
mol.addAtom should check if it's already present
cloneable
atom.setInRing