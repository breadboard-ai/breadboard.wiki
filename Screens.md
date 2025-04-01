This is a proposal to revamp the app view.

The app consists of screens.

Each step produces zero or more screens.

A typical step can produce two types of screens, loosely mapping to the state of the step.

- **Progress** screen --  when the step wants to show intermediate results to the user.
- **Input** screen -- when the step is requesting information from user.

## Showing Progress

The **Progress** screen matches to an `output` event that is labeled (TBD how) as "progress". The "output" shows some intermediate results. This screen has a "Continue" button on it, which allows the user to pause to examine what before moving on.

When the **Progress** screen is presented to the user, the run does not stop, which means that multiple screens may be created by the step (or the following steps) while one screen is presented. This allows the author of the flow to create stacks of screens that are shown to the user while the run continues.

This is particularly useful in situations when the steps that follow take a long time (a trick similar to those in early phone startup screens -- entertain the user while frantically doing the work in the background).

By default, all outputs of steps are presented as progress screens. The author should have a choice to disable that per step.

## Showing Input

The **Input** screen matches to a pair of `output` + `input` events from the step that are labeled (TBD how) as "input". The `output` event is an opportunity to show some intermediate results and the `input` event pauses the run to ask user for input.





