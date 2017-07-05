### Graph Basics

![](https://www.safaribooksonline.com/library/view/tensorflow-for-machine/9781939902351/assets/basic_add_graph.png)

#### Understanding Graphs

![](![](https://www.safaribooksonline.com/library/view/tensorflow-for-machine/9781939902351/assets/dataflow_basic.png))

* Values flowing in the graph 5 & 3, They may be coming from different graph, data file, or may be manually entered
* Init values is passed to two explicit nodes ( a & b )
* Values of a & b are passed to c & d, where ops takes place
* Output of these nodes goes to another nodes
* Nodes in TensorFlow are also known as Op or Operation

a = input1; b = input2;
c = a +b; d = a * d;
e = c + d

![](https://www.safaribooksonline.com/library/view/tensorflow-for-machine/9781939902351/assets/dataflow_many.png)

![](https://www.safaribooksonline.com/library/view/tensorflow-for-machine/9781939902351/assets/abstracted_graph.png)

### Defining Computation Graphs in TensorFlow
* Define the computation graph
* Run the computation Graph

#### tf.constant() 
creats a "constant" op. It takes a single value & output same value to nodes directly connected.

![](https://www.safaribooksonline.com/library/view/tensorflow-for-machine/9781939902351/assets/vector_graph.png)