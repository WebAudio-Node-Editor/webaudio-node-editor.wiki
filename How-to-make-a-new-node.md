Reading through this guide should give you a rough sense of how Rete and this project work under the hood.

### 1. Copy `src/rete/nodes/NodeTemplate.tsx` and rename it as needed.
This file contains the basic code structure for a node and some examples. Note that the naming convention is just the node name, or EditorNodeName if the node name overlaps with the AudioNode's name from WebAudio. Don't forget to change the class name too.
### 2. Implement the node following the examples and structure in the template file.
Note that there are three main parts to a node's code: the class declaration/constructor, the data() method, and the serialize() method.

The class declaration defines the node's inputs, outputs, and controls (in that order), and the constructor is where you configure those inputs/outputs/controls. 

The data() method is where inputs and controls are processed to create an output(s). Note that all outputs should be AudioNodes and all inputs should be AudioNode[].

The serialize() method returns a JSON object containing any initial values that are needed to rebuild a node after importing. Notice that the output of serialize should match the `initial` parameter of the class constructor.

### 3. Add the new node to `src/rete/imports.ts`.
Follow the pattern of the other nodes already there. Just call the constructor of your node; the `data` variable is the output of serialize() and therefore the `initial` parameter of the constructor.