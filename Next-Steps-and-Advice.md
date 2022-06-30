## Next steps

Aside from the "what needs to be done" sections of the [Current State of DF Designer](https://github.com/deepmipt/dialog_flow_designer/wiki/Current-State-of-DF-Designer) page, which serve as a general guide, here are a few concrete next steps:

 1. Read through the whole wiki and the all the code.
 2. Layout algorithm: writing a better from scratch or otherwise improving the existing one. This task is pretty much self contained in the [`layout.ts` file](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/utils/layout.ts).
 3. Getting node adding to work would be a good next step. The logic is pretty much there in `store.ts` (`addTransToStaging` and `addNewNode` actions, though they might contain bugs). They need to be hooked up to the callback in `CanvasNode.tsx`, and then, if the layout algo is good, node adding should work.
 5. Making the node layout positions a derived state would also be neat, as discussed [here](https://github.com/deepmipt/dialog_flow_designer/wiki/Current-State-of-DF-Designer#store--state-management). This either means porting to another state management library, or some adding some middleware for zustand.
 6. If both the layout algorithm and the store are revamped, making nodes draggable (see [this](https://github.com/deepmipt/dialog_flow_designer/wiki/Current-State-of-DF-Designer#node)) should not be difficult. Use transient updates to make it fast. Perhaps it would be even worth it to add a second store for this frequently changing values (node offsets and view transform) to avoid many calls to selector functions across the app.
 6. The next big project will probably be the sidebar.

## Advice and Ideas

Just a few ideas, thoughts I haven't had the chance to realize myself.

### Storybook and Chromatic

There is a storybook set up for the editor, and a CI deployment to [Chromatic](https://www.chromatic.com/) could speed up the feedback loop on new UI features greatly. The `nightly.yml` workflow already has this step, but a project needs to be set up on chromatic.com and the token from that needs to be added to the GitHub repo's secrets (which requires an admin). See [this page](https://www.chromatic.com/docs/github-actions) for details.

### Autocomplete

Following Daniel Kornev's idea, I've made a demo of an autocomplete feature, that could vastly speed up the creation of scenarios. The details of this are best discussed with Daniel himself, but I will link here the source of this small demo, in case it is of any use:
[df-autocomp-demo.zip](https://github.com/deepmipt/dialog_flow_designer/wiki/df-autocomp-demo.zip)

### Adapting to Dream Builder

One of the long term goals of DF Designer, is that it needs to be compatible with the upcoming Dream Builder project. With the current architecture, this should not be impossible: the editor frontend can, in principle run in the browser, with only changing the [`messaging.ts`](https://github.com/deepmipt/dialog_flow_designer/blob/main/packages/editor/src/messaging.ts) file, adapting it to talk to some remote backend. The challenge is of course writing this compatible backend, but perhaps reusable parts of the extension package could be extracted to another package to facilitate this.

In any case, keeping this long-term goal in mind is super important, to avoid making any design decision that makes the adaptation more difficult.
