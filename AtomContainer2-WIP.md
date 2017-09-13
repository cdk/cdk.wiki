# AtomContainer2

CDK v2.1 brings in a large functional change to it's core molecule representation. The primary interface for handling connection tables is still ``IAtomContainer`` however a new implementation has been added that provides useful methods for
writing efficient algorithms.

### ``atom.getIndex()`` and ``bond.getIndex()``

Atoms and bonds now know their index in the 'parent' atom container and can be access in *O(1)* time.

```java
IAtomContainer mol = ...;
int aidx = mol.getAtom(0).getIndex();
int bidx = mol.getBond(0).getIndex();
```

### ``atom.bonds()`` and ``atom.getBondCount()``

Each atom knows and tracks it's adjacency information, providing again O(1) access to the bond count and an iterator to the connected bonds. In previous versions access the connected bonds via ``mol.getConnectedBondList(atom)`` did an O(N) scan over the entire bond list.

```java
IAtomContainer mol = ...;
IAtom atom = mol.getAtom(0);
int   deg = atom.getBondCount();
for (IBond bond : atom.bonds()) {
  IAtom nbr = bond.getOther(atom): 
}
```

### ``atom.getContainer()`` and ``bond.getContainer()``

Atoms and bonds also contain a reference to the container they belong.

## Reusing atoms/bonds in multiple containers

A challenge in the CDK API is that atoms and bonds can appear in multiple containers. This is still the case with the new implementation but introduces a major caveat that the atom put into the container is not the same reference that comes out. However they can affect each others properties. Essentially each atom is boxed up with in a indirect wrapper, study the following piece of code carefully:

```java
IAtom atom = ...;
IAtomContainer mol1 = ...;
IAtomContainer mol2 = ...;

mol1.addAtom(atom);
mol2.addAtom(atom);

atom.getContainer(); // still null
mol1.getAtom(0).getContainer(); // mol1
mol2.getAtom(0).getContainer(); // mol2

mol1.getAtom(0) == atom; // false
mol2.getAtom(0) == atom; // false
mol1.getAtom(0).equals(atom); // true
mol2.getAtom(0).equals(atom); // true

mol1.getAtom(0).setFormalCharge(-1); // changes in all cases
atom.getFormalCharge() == -1; // true!
mol2.getAtom(0).getFormalCharge() == -1; // true!
```

Further discussion on safe usage is provided later.

## Activation

The ``AtomContainer2`` can be activated by setting the environment or system property ``CdkUseLegacyAtomContainer`` boolean to false. 

``
$ CdkUseLegacyAtomContainer=0 java -jar myapp.jar
$ java -jar myapp.jar -DCdkUseLegacyAtomContainer=false
``

The ``ChemObjectBuilder`` instance will then create ``AtomContainer2``s.

```java
IAtomContainer mol = SilentChemObjectBuilder.getInstance().newAtomContainer();
```

Default values currently schedule:

* 2.1 ``CdkUseLegacyAtomContainer=t`` (AtomContainer is default)
* 2.2 ``CdkUseLegacyAtomContainer=f`` (AtomContainer2 is default) - pushed down if issues identified by comunity
* 2.x ...
* 3.0 (original AtomContainer removed)

## Benchmark

```java
private static void TraversePart(int[] parts, int part, IAtom atom,
                                 IAtomContainer mol) {
    parts[mol.indexOf(atom)] = part;
    for (IBond bond : mol.getConnectedBondsList(atom)) {
        IAtom other = bond.getOther(atom);
        if (parts[mol.indexOf(other)] == 0)
            TraversePart(parts, part, other, mol);
    }
}

private static int ConnectedComponents(int[] parts, IAtomContainer mol) {
    int numParts = 0;
    for (IAtom atom : mol.atoms()) {
        if (parts[mol.indexOf(atom)] == 0)
            TraversePart(parts, ++numParts, atom, mol);
    }
    return numParts;
}
```
```java
private static int[] MorganNumbers(IAtomContainer mol) {
    int[] prev = new int[mol.getAtomCount()];
    int[] next = new int[mol.getAtomCount()];
    for (int i = 0; i < mol.getAtomCount(); i++)
        prev[i] = mol.getAtom(i).getAtomicNumber();
    for (int i = 0; i < mol.getAtomCount(); i++) {
        for (int j = 0; j < mol.getAtomCount(); j++) {
            IAtom atom = mol.getAtom(j);
            for (IBond bond : mol.getConnectedBondsList(atom))
                next[j] += prev[mol.indexOf(bond.getOther(atom))];
        }
        System.arraycopy(next, 0, prev, 0, prev.length);
        Arrays.fill(next, 0);
    }
    return prev;
}
```

# Benchmark

Mol per min (measured on ChEMBL 23) from SMILES 

| Measure             | Improvement | AtomContainer | AtomContainer2 | 
|---------------------|-------------|---------------|----------------| 
| SmilesParse         | 0.90        | 9,416,331     | 8,504,450      | 
| GraphUtil           | 1.03        | 5,024,326     | 5,194,322      | 
| AssignAtomType      | 0.98        | 6,338,026     | 6,231,312      | 
| Gen2DLayout         | 1.07        | 117,597       | 126,366        | 
| PathFingerprint     | 0.95        | 6,212,633     | 5,877,863      | 
| ConnectedComponents | 2.05        | 3,649,471     | 7,498,315      | 
| MorganNumbers       | 18.17       | 87,524        | 1,590,343      | 

# Gotchas

* Use interfaces rather than concrete types
* Use object and not reference equality for atoms and bonds - ``if (atom.equals(other))`` not ``if (atom == other)``
* Deref custom atom implementations
* Avoid cloning
* Avoid mixing implementations
* Add atoms before bonds
* Modifying original bonds after adding to a container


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