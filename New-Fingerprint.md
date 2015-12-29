# New Fingerprint (nfp)

Improved API for the representation, storage, scoring, and indexing of fingerprints.


### FPS IO

```java
try (FpsInput  in  = new FpsInput("chembl_20.fps");
     FpsOutput out = new FpsOutput("chembl_20.fps.2")) {
  
  out.writeHeader(in.getHeader());
  
  Fp fp = new BinaryFp(in.getFpLen());

  while (in.read(fp)) {
    out.write(fp);
  }
}
```

### Indexing

```java
FpSimIdx idx = ...;


```

