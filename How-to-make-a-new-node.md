Reading through this guide should give you a rough sense of how Rete and this project work under the hood.

### 1. Copy src/rete/nodes/NodeTemplate.tsx and rename it as needed.
This file contains the basic code structure for a node and some examples. Note that the naming convention is just the node name, or EditorNodeName if the node name overlaps with the AudioNode's name from WebAudio. Don't forget to change the class name too.
### 2. Implement the node following the examples and structure in the template file.
Note that there are two main parts to a node's code: the class declaration/constructor and the data() method.