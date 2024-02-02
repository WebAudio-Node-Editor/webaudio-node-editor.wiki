Reading through this guide should give you a rough sense of how Rete and this project work under the hood.

### 1. Copy `src/rete/nodes/NodeTemplate.tsx` and rename it as needed.
This file contains the basic code structure for a node and some examples. Note that the naming convention is just the node name, or EditorNodeName if the node name overlaps with the AudioNode's name from WebAudio. Don't forget to change the class name too.
### 2. Implement the node following the examples and structure in the template file.
Note that there are three main parts to a node's code: the class declaration/constructor, the data() method, and the serialize() method.

The class declaration defines the node's inputs, outputs, and controls (in that order), and the constructor is where you configure those inputs/outputs/controls. 

The data() method is where inputs and controls are processed to create an output(s). Note that all outputs should be AudioNodes and all inputs should be AudioNode[].

The serialize() method returns a JSON object containing any initial values that are needed to rebuild a node after importing. Notice that the output of serialize should match the `initial` parameter of the class constructor.

### 3. Add the new node to `src/rete/imports.ts`.
Follow the pattern of the other nodes already there. Just call the constructor of your node; the `data` variable is the output of serialize() and therefore the `initial` parameter of the constructor. The name checked in the switch statement should be the LABEL of your node, as defined in the constructor.

### 4. Add the new node to a category in `src/rete/default.tsx`.
![image](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/assets/55116848/f625dd58-195a-4433-bf98-bfc7a17df657)

Source nodes are generally the "starting point" of an audio signal, processor nodes act on a signal input and modify it, input nodes work with user input, and output nodes are the endpoints of your signal.

### 5. Add the new node to the context menu in `src/rete/default.tsx`.
Without this step, you will not be able to create an instance of the node in the editor. This step should be fairly easy to figure out.

![image](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/assets/55116848/f3c3304a-db78-4b03-8922-5646f2c0d93b)

After these steps, you should now be able to use the context menu in the webapp to create and use your node. You may need to adjust the width and height of your node in the original file for the node.

### 6. (Optional) Create an example using your node.
See the [example creation tutorial](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/wiki/How-to-create-an-example).
