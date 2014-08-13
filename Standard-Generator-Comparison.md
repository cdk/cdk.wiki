```java
Font font = new Font("Arial", Font.PLAIN, 24);
        

AtomContainerRenderer renderer  = new AtomContainerRenderer(Arrays.asList(new BasicSceneGenerator(),
                                                         new StandardGenerator(font)),
                                                  new AWTFontManager());
Renderer2DModel rendererModel = renderer.getRenderer2DModel();
        
   
        rendererModel.set(StandardGenerator.AtomColor.class,
                          new UniColor(Color.BLACK));
        rendererModel.set(StandardGenerator.Visibility.class,
                          SymbolVisibility.iupacRecommendations());
        rendererModel.set(StandardGenerator.StrokeRatio.class,
                          0.8);
        rendererModel.set(StandardGenerator.SymbolMarginRatio.class,
                          4d);
```

<img width="256" src="http://cdk.github.io/cdk/img/stdgen/comparison/stdgen-caffeine.svg">
<img width="256" src="http://cdk.github.io/cdk/img/stdgen/comparison/wikipedia-caffeine.svg">

"<a href="http://commons.wikimedia.org/wiki/File:Koffein_-_Caffeine.svg#mediaviewer/File:Koffein_-_Caffeine.svg">Koffein - Caffeine</a>" by <a href="//commons.wikimedia.org/wiki/User:NEUROtiker" title="User:NEUROtiker">NEUROtiker</a> - <span class="int-own-work">Own work</span>. Licensed under Public domain via <a href="//commons.wikimedia.org/wiki/">Wikimedia Commons</a>.
