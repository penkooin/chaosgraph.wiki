## Intro  
ChaosGraph provide event process method to interact between chart selection event and developer codes programmatically. By doing this, a developer can get more information of selected chart and element values. Therefore the developer able to make more interactive Graphics Services that can communicate with the chart.

<br><br>

## Example code  

1. Crete graph object.
2. Choose object to implement 'GraphSelectionListener' and implement 'onMouseOverGraph', 'onMousePressedGraph' and 'onMouseReleasedGraph' method to receive event object.
3. Add listener object to graph object.
4. Make process code when a event is into above three kind of method.

* Below codes is example of event process with using anonymous listener.  

```
public List<Object> xIndex = ...
public List<Double> yIndex = ...
GraphElements graphElements = new GraphElements(GRAPH.AREA, xIndex, yIndex);

AbstractGraph graph = new AreaGraph(graphElements, 800,, 600);
graph.addGraphSelectionListener(new GraphSelectionListener() {

    @Override
    public void onMouseOverGraph(GraphOverEvent goe) throws Exception {
	//Get selected element
	GraphElement ge = goe.getGraphElement();
	//Get values of selected element
	List<Double> values = ge.getValues();
	//Get selected value in values
	double value = ge.getSelectedValue();
	//Get selected index in values
	int index = ge.getSelectedValueIndex();
    }

    @Override
    public void onMousePressedGraph(GraphPressEvent gpe) throws Exception {
	GraphElement ge = gpe.getGraphElement();
	AbstractGraph graph = (AbstractGraph)ge.getGraph();

	//Toggle graph background color when user select a element and click.
	if(graph.getGraphBgColor().equals(Color.white)) {
		graph.setGraphBgColor(Color.black);
	} else {
		graph.setGraphBgColor(Color.white);
	}
    }

    @Override
    public void onMouseReleasedGraph(GraphReleaseEvent gre) throws Exception {
    }
});
```

