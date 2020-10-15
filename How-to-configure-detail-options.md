## Intro
The chart options provide various visual effects and functionalities that a way of excellent expression be presented to users.
By following below, you able to how detailed options interact with visual chart area whereby you can understand the option mechanism.

## Chart options  
* Setting interpolation option with Line and Area charts.
```
public AbstractGraph graph;  
graph = new LineGraph(graphElements, 800, 600);

//Set to interpolate line style to Line chart. As if you using this option, It's will be applied.
graph.setInterpolateType(INTERPOLATE.SPLINE);

//Set the interpolation precision to 9 times. More precision value to get more smooth curve.
graph.setInterPolateScale(9);
```
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/line_interpolate.PNG" width="350" height="280">
<figurecaption>Interpolation Line chart</figurecaption>
</figure>  
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/area_interpolate.png" width="350" height="280">
<figurecaption>Interpolation Area chart</figurecaption>
</figure>  

* Setting y axis limit value - resized chart by this value to set proper size  

```
public AbstractGraph graph;  
graph = new AreaGraph(graphElements, 800, 600);

//set chart y axis limit value to 500. default value is maximum of y axis values of elements.
graph.setLimit(300);
//set char y axis limit value to 1000.
graph.setLimit(1000);

```
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/area_limit_300.png" width="350" height="280">
<figurecaption>Setting to 300</figurecaption>
</figure>
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/area_limit_1000.png" width="350" height="280">
<figurecaption>Setting to 1000</figurecaption>
</figure>

* To set grid style, color, thickness

```
public AbstractGraph graph;  
graph = new LineGraph(graphElements, 800, 600);
//graph.setShowGridX(false);
//graph.setShowGridY(false);
graph.setGridSize(2);
graph.setGridYColor(Color.gray);
graph.setGridStyle(GRID.DOT);
```

<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/line_grid_true.png" width="350" height="280">
<figurecaption>Line grid</figurecaption>
</figure>
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/line_grid_false.png" width="350" height="280">
<figurecaption>No grid</figurecaption>
</figure>
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/line_grid_style.png" width="350" height="280">
<figurecaption>Dot line style grid with 2 pixel thickness</figurecaption>
</figure>

<br><br>

## Visual options  
* chart attributes  
```
public AbstractGraph graph;  
graph = new BarGraph(graphElements, 800, 600);  

//set chart background white(default)
graph.setGraphBgColor(Color.white);
//set chart background black
graph.setGraphBgColor(Color.black);  
//set chart background yellow
graph.setGraphBgColor(Color.yellow);
```

<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/BAR.png" width="250" height="200">
<figurecaption>white</figurecaption>
</figure>
<figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/BAR_BLACK.PNG" width="250" height="200">
<figurecaption>black</figurecaption>
</figure>
<img src="https://github.com/9ins/chaosgraph/blob/master/pic/BAR_YELLOW.PNG" width="250" height="200">
<figurecaption>yellow</figurecaption>
</figure>


