This is a detailed overview of the current state of the project's main components. This document assumes familiarity with DFF, and DF Designer's goals, use, and main concept.

The extension is divided into 3 main components:

 - Extension Process `packages/extension`
 - Python Server `packages/df-parser-server`
 - Webview `packages/editor`

## Python Server (`packages/df-parser-server`)

A process written in Python, responsible for translating between the parsed plot format (JSON/YAML) and DFF python code. To speed up the conversion, the python process will keep running in the background. It will receive commands and respond via pipe, in JSON.

The parser's interface should support the following commands (their handlers already implemented in TypeScript [here](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/extension/src/services/PyServer.ts#L108)):
 - `parseSrc` - Parse the given Python source code into a plot representation and return it in JSON
 - `putObj` - Update a DF object in the plot with the given attributes. The object could be a flow, plot, node, etc.
 - `postObj` - Create a new DF object in the plot.
 - `delObj` - Delete a DF object from the plot.

Packaging a python component with a VSCode extension is not trivial. There are two ways of going about it in DF Designer
 1. With [zipapp](https://docs.python.org/3/library/zipapp.html)
This is good if we only have pure Python dependencies, which can be the case. Zipapp simply bundles a Python script with all its dependencies into a zip file, which the Python interpreter can directly execute. The only reason not to use this, is that it seems [LibCST](https://github.com/Instagram/LibCST), the library upon which the parser depends heavily, seems to be quietly working on a [native version written in Rust](https://github.com/Instagram/LibCST/tree/main/native), boasting improved performance. This is still in development though, and completely undocumented. All other dependencies are pure Python.
 2. In a wheel, installed locally with pip
To have native dependencies, we need to install our dependencies with pip. The easisest way to do this, is to build our Python server into a wheel, ship that with the extension, then install the wheel into a virtual environment when the extension is installed (or rather first activated, since there is no install hook).

In conclusion, for a first release, zipapp would be recommended, and when LibCST's Rust implementation goes live, switch to the more involved wheel distribution method.

While the new parser is in development, this component is stubbed out (see [Extension process](#extension-process)).

**What is done**

 - There is an old implementation of the parser in [DD-IDDE](https://github.com/deepmipt/dd-idde/tree/vscode_dm/python-shell-scripts)
     - This parser was implemented as two separate one-off processes (one for python -> graph, other graph -> python)
     - If need be, this parser can be repurposed for a first demo, although it is far from optimal.
 - There is a new parser being developed separately from DF Designer [here](https://github.com/kudep/dff-parser/pull/1).
     - This will be a library that the df-parser-server package can consume and wrap it in a server
     - Currently, it only does python -> graph conversion in a limited form. Development is stalled as of July 2022.

**What needs to be done (when df parser is ready)**
 - Wrap the new parser in a daemon service
 - Add caching to python parsing (keep the parsed python AST in memory)
 - Integrate with the extension process

## Extension Process (`packages/extension`)

This is the NodeJS process that is launched by VSCode when the extension is activated. It interfaces with all other components and VSCode.

The entrypoint is `src/extension.ts`, but that's just a few lines of bootstrapping. More important is the `src/services` folder that contains the classes which need to be instantiated when the extension is activated. Right now, there are two: [`DfEditorProvider`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/extension/src/services/DfEditorProvider.ts), and [`PyServer`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/extension/src/services/PyServer.ts).

`DfEditorProvider`'s responsibility is to register a custom editor for Python files, initiate a `DfDocument` object for each script opened with the custom editor, and a `DfView` object for each opened DF Designer editor.

[`DfDocument`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/extension/src/DfDocument.ts) objects receive events from the editor view and VSCode, invoke the Python server, and update the underlying text document or the graph in the editor.

[`DfView`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/extension/src/DfView.ts) objects also receive events from the editor view and VSCode, but they are only concerned with view related commands (of which there are none, as of right now, but for example we might add a VSCode command for focusing the node under the cursor: this would be handled by `DfView`).

There is one quirky thing in `DfView`: to have hot reload during development, when an env variable is set, instead of displaying the bundled webview, it tries to connect to a Vite dev server (see [Webview](#webview)). This should not effect the production build, but it is important to be aware of it during development.

`PyServer` interfaces with the Python server. It should be able to bootstrap (ie. check for local Python installation, install Python dependencies if needed), launch, and monitor the server process, as well as talk to it via stdio.

As mentioned in the [Python server section](#python-server), the parser is not yet fully functional. To avoid stalling Designer's development, currently there's a YAML stub mode enabled in [`PyServer`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/extension/src/services/PyServer.ts): instead of calling the external process, it loads YAML files (with `js-yaml`) as if they were the output of DF Parser ([example YAML output](https://github.com/kudep/dff-parser/blob/896dae2e86f5e78b75dc51bae7423394e3c21529/parser_output.yaml)) and passes that along to the editor. There are also methods for updating this YAML file, emulating the parser's interface (see [Python Server](#python-server)).

### What is done
 - Extension process is mostly in place, with all the main classes and services.
 - `DfDocument`, `DfView` classes are finished except for the missing event handlers
 - `PyServer` functional with the YAML mode
 - `DfEditorProvider` finished
 
### What needs to be done:
- As more functionality is added to the editor, add the corresponding event handlers to `DfDocument` ([here](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/extension/src/DfDocument.ts#L47)) and `DfView` ([here](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/extension/src/DfView.ts#L43)).
- When the Python server is ready with the new parser
    - Add bootstrapping (check Python and install dependencies)
    - Uncomment the stubbed out functions and remove YAML mode
- (Possibly) Add more services, like a command handler for registering VSCode commands.

## Webview (`packages/editor`)

A React application, responsible for rendering the graph and allowing the user to edit it.

Current stack:
 - Typescript built with [Vite](https://vitejs.dev/)
 - React
 - [Zustand](https://github.com/pmndrs/zustand) for state management
 - Storybook *(isolated component development, BDD and snapshot testing)*

Here are the webview's main responsibilities:
 
### Graph Construction & Automatic Layout

The editor receives from the extension a plot object (see [TS definition](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/shared-types/df-parser-server.ts#L9)), that is fundamentally pretty much the same as the Python code that it was generated from. (For the exact spec of this format, consult with Denis Kuznetsov.) Converting this into a visual [graph](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/editor/src/types.ts#L35) (list of nodes and edges between them) happens in [plotToGraph()](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/utils/plot.ts), which is invoked by store actions. 

_IMPORTANT:_ The word "node" can, unfortunately, have different meanings throughout the codebase. When talking about the DFF plot, eg. in the parser "node" means a system response node, which are connected to each other via transitions. In the editor however both system responses and transition may be referred to as nodes (since both are rendered on the canvas as nodes), both of which are connected to each other via edges. Feel free to fix this, if a suitable synonym is found.

After we have graph (nodes and edges), we need to compute a layout for them. This is done in [layout.ts](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/utils/layout.ts#L8). As of July, the latest algorithm is a custom one, the result of a few weeks of experimentation. It looks like the following:
 1. We organize the nodes into trees. Given that the plots are supposed to represent conversational flows, this generally works well, aside from a few loops and forward-links.
 2. We perform an iterative optimization, similar to a force-based algorithm, but only on the vertical axis. Here we optimize for shorter edges and the clustering of flows (nodes are always grouped into flows, and we try to minimize the total distance between all nodes within the same flow).
 3. On the horizontal axis nodes are laid out according to their depth.
 4. Final coordinates are computed, according to a tree-layout, taking into account the relative ordering obtained in the 2. step.

This algorithm, while, functional, is far from optimal, both in terms of visuals and performance. Perhaps it would be worth investigating other methods, or otherwise optimizing this one is high priority. In improving the layout, a greater number of scenarios written with DFF should be helpful, which are in progress, as of writing this.

One more nuance of the graph construction is what I call virtual nodes. These are nodes which should be rendered only under certain conditions, do not always come directly from the plot, and most importantly they should never be saved to the plot. Currently, I can see two cases of them:
 - Transition nodes in the process of adding (staging nodes) - because of how DFF is designed, we cannot save a transition while its target does not exists (since the target's id is its key in the transition dictionary). Still it is logical that while building a scenario the user first adds the transition, and only then the response node that follows. To be able to handle this temporary state, we add the "dangling" transition to the virtual nodes (+a virtual edge connecting it to the previous node), and when its target response is created, we save them together and remove the staging instance.
 - Global/local nodes - In the DFF spec, GLOBAL/LOCAL nodes are a set of attributes (often transitions) that apply to every single response node in the plot (or in the flow, in the case of LOCAL). Therefore, transitions defined in a GLOBAL node, would apply to every other node, but drawing them on the graph that way would just create clutter. Therefore, the idea is to only show them for the currently selected/focused node. This could also be done with the virtual graph.

The virtual graph is like a layer that sits atop the regular graph. During layout, the two should be combined, so as to allocate space for the currently visible virtual nodes.

### Store / State management

The editor has a central store, currently using zustand (see [store. ts](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/store.ts)). The store keeps the currently displayed graph and the viewport state. Generally, most state and state logic should be moved to the store, and kept out of components.

I chose zustand, because it provided an easy way for [transient updates](https://github.com/pmndrs/zustand#transient-updates-for-often-occurring-state-changes): updating refs with callbacks wihtout having to trigger a react re-render. This is excellent for both the view transform and updating node position during drag&drop (a feature under discussion as of now), since both have frequent updates on mouse move events.

One big exception right now are the computed layout positions. They are stored in a `useMemo` hook in the `Canvas` component. This is because keeping it in the store, recomputing it each time, when either the virtual or the regular graph changes, would add a bunch of unnecessary clutter to the store actions. But keeping it in the component is not idea either. The layout is basically derived state (with the graph as dependency), but zustand, being minimal, does not have any primitives for handling derived state. Perhaps some other state management library should be considered, like [nanostores](https://github.com/nanostores/nanostores). Transient updates should still be possible with this, by calling the subscribe function in a `useEffect`

### Canvas Component

The main viewport that renders the editable graph. Handles zooming, panning, layout (as of now, subject to change) and rendering the graph.

The component's DOM has two wrapper divs: the "canvas" - this is the outer static window with a fixed size, and the inner "viewport" - the viewport transform is applied to this div, so its position relative to the canvas and its dimension change.

Most of the code in this component is concerned with implementing the pan/zoom. This is done by keeping the overall viewport transform in a 4x4 matrix and at each input (pan or scroll) multiplying it by some other matrix (see [here](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/editor/src/canvas/Canvas.tsx#L61) and [here](https://github.com/deepmipt/dialog_flow_designer/blob/19b426307b802c4bee2a9f7651aa87db52c4bbe6/packages/editor/src/canvas/Canvas.tsx#L91)), the math being handled by the library [Rematrix.js](https://github.com/jlmakes/rematrix). Then the computed transform is simply passed in to the viewport div's `transform` CSS property.

For large graphs the rendering can get hogged down by the large amount of components. A simple viewbox-based culling should solve that easily.

### Node

The nodes on the canvas are implemented in two separate components: [`Node`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/canvas/Node.tsx) and [`CanvasNode`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/canvas/CanvasNode.tsx).

The former is a "dumb" component: it simply takes a GNode object and renders it. The latter adds the "smart" functionality - which right now consitutes only the handling of the `add` event and the hovering. But when the layout positions are moved back to the store, this component should handle getting those positions as well.

Node drag&drop (currently commented out) is also implemented in `CanvasNode`. Although this feature is under discussion from a product perspective, when added back it, the position of dragged nodes should be handled separately from the layout positions, rather added as an offset on top of that. This is so that, if a new branch of nodes is added under a dragged node, for example, the node is still moved up to make space.

The edges between nodes are rendered by the [`Edge` component](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/canvas/Edge.tsx). If the logic here gets more complex (), separating it into a "smart/dumb" part might make sense.

### Sidebar

This component remains TODO as of right now. Refer to the figma designs for a concrete idea of what this should look like, but generally it should be on the same level as the Canvas component, and be hooked in to the same store.

### What is done

 - Canvas navigation
 - Basic layout
 - Node & edge rendering
 - Storybook
 - CI builds

### What needs to be done

 - Improve layout algorithm
 - Sidebar
	- Seperate editors for each context (conditions, response)
 - Adding transitions
	- Integrate recommendation system
	- Allow connecting to existing nodes
 - Adding nodes
 - Renaming, deleting nodes

