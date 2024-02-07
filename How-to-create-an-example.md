This guide will show you how to add an example to the preloaded examples in the bottom left of the webapp.

![image](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/assets/55116848/2bc7e077-1c41-4160-9ca4-cfb78896d1fd)

1. Assemble your nodes in the webapp according to exactly what you want to be shown in the example.

2. Hit "Export to file" in the bottom right and save the resulting .json file into src/rete/examples.

3. In src/rete/default.tsx, import your example (with any name you want), following the pattern below:

![image](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/assets/55116848/61996544-3a6e-4687-b346-3b8ae9b237ae)

4. Register your example in src/rete/default.tsx, adding a name and concepts/description.

![image](https://github.com/WebAudio-Node-Editor/webaudio-node-editor/assets/55116848/69473b17-bc64-4358-8f50-d6df07ae457c)

At this point, the example should show up in the list on the webapp and be loadable. You're all set!