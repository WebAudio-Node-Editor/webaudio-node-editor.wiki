Only the most relevant files and folders are listed here.

* `src`
    * `pages` - code for the other two pages on the website (Blog and Documentation)
    * `rete`
        * `controls` - all code for custom controls; one file per control
        * `examples` - JSON files for the built-in examples on the webapp
        * `nodes` - all code for custom nodes; generally one file per node, but some closely related nodes are in the same file
            * `NodeTemplate.tsx` - an example node to base your own implementations off of
        * `styles` - custom styling code for aesthetics; one file per type of stylable object
        * `default.tsx` - Where all components for the node editor are put together and the editor itself is created.
        * `imports.ts` - Code for importing/exporting node setups.
    * `App.tsx` - For all intents and purposes, the homepage, along with its styling and buttons.