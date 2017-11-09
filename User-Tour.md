# Beachfront User Tour

The user tour in Beachfront is intended to give a new user a basic introduction to the Beachfront user interface and product capabilities.  It mostly follows a similar path to that described in the [Beachfront User's Guide](https://github.com/venicegeo/bf-docs/blob/master/readme.md).  Start the tour by clicking on the tour bus icon in the navigation sidebar.  Once you start the tour, you cannot interact directly with the application until you close the tour.  This prevents the user from changing the state of the application in such a way that the tour no longer knows how to proceed.

## User Tour Implementation

The NPM module, [react-user-tour](https://github.com/socialtables/react-user-tour), is used for the basic framework for the tour.  It handles the basic rendering of the dialog boxes, including positioning around the current active element and basic navigation from step to step.  This module is _very_ basic, but does have the _basic_ API hooks required to change application state as the user navigates from step to step.

One goal when implementing this tour is to impact the actual application code as little as possible.  Most of the code is contained in two files:

* `src/components/Tour.tsx`
* `src/components/Tour.css`

There is some code in `src/components/Application.tsx` and `src/components/Navigation.tsx` to load and start the tour.

The central React component to the tour is `<UserTour/>` with one required property, `application`, providing access to the central Beachfront `<Application/>` component.

The steps in the tour are hard-coded in `src/components/Tour.tsx` as an attribute of the `<UserTour/>` component.  Most of the properties of each step are used as described in the [react-user-tour](https://github.com/socialtables/react-user-tour) documentation, however, I have made a few additions:

* `hideArrow` — _(Optional)_ A boolean value indicating if the arrow should be hidden.  Defaults to `false`.
* `before` — _(Optional)_ A function returning a promise that will be executed and resolved _before_ the tour moves into this state.
* `after` — _(Optional)_ A function returning a promise that will be executed and resolved _after_ the tour moves from this state and before moving to the next state.

State changes are executed using the `gotoStep(n: number): Promise<any>` function where `n` is the number of the step being entered.  Returned is a promise that is resolved _after_:

1. The `after` function for the step being exited is executed and its promise resolved.
1. The `before` function for the step being entered is executed and its promise resolved.
1. The element specified by the `selector` property of the step is scrolled into view, if necessary.

The above actions occur synchronously in the prescribed sequence.