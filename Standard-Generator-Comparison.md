A popular defacto style used for depicting structures is 'ACS 1996' (see. [Structure_drawing, Wikipedia](http://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style/Chemistry/Structure_drawing)). This style can be approximated with the follow standard generator configuration.

```java
// 26 pt is also okay
Font font = new Font("Arial", Font.PLAIN, 24);

// note the font manager is not used
AtomContainerRenderer renderer 
  = new AtomContainerRenderer(Arrays.asList(new BasicSceneGenerator(),
                                            new StandardGenerator(font)),
                              new AWTFontManager()); 

Renderer2DModel rendererModel = renderer.getRenderer2DModel();
rendererModel.set(StandardGenerator.AtomColor.class,
                  new UniColor(Color.BLACK));
rendererModel.set(StandardGenerator.Visibility.class,
                  SymbolVisibility.iupacRecommendations());
rendererModel.set(StandardGenerator.StrokeRatio.class,
                  0.85);
rendererModel.set(StandardGenerator.SymbolMarginRatio.class,
                  4d);
```

Using the above configuration, the following SVG can be generated. It is shown beside the current wikipedia SVG (attributed below).

<p align="center">
<img width="256" src="http://cdk.github.io/cdk/img/stdgen/comparison/stdgen-caffeine-1.svg">
<img width="256" src="http://cdk.github.io/cdk/img/stdgen/comparison/wikipedia-caffeine.svg">
</p>

"<a href="http://commons.wikimedia.org/wiki/File:Koffein_-_Caffeine.svg#mediaviewer/File:Koffein_-_Caffeine.svg">Koffein - Caffeine</a>" by <a href="//commons.wikimedia.org/wiki/User:NEUROtiker" title="User:NEUROtiker">NEUROtiker</a> - <span class="int-own-work">Own work</span>. Licensed under Public domain via <a href="//commons.wikimedia.org/wiki/">Wikimedia Commons</a>.

# Scaling

_John M - todo, tutorial or correctly sizing PDF/SVG output_
