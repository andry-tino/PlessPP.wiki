The project has a few constraints in mind for the final product which are described in this page. 

## Requirements
Requirements are expressed in the [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method) convention.

### Must have
The final product MUST have the following properties (order of priority):

1. **Easy to use:** The system must be usable for all kinds of people: PMs, managers, experienced presenters, students, developers, normal people, my grandma, etc.
2. **Easy to setup:** The system must be quick to set up, namely it should not add more actions than those required for starting a PowerPoint presentation.
3. **Transparent:** The system must not be noticeable. Namely, the audience should wonder how the hell the presenter can change slides without using a remote controller.

### Should have
The final product SHOULD have the following properties:

1. **Easy to install/deploy:** The system should not take long to install.
2. **Availability:** The system should be always be ready-to-deploy just by having Internet connection.

## Simplifications
Listing simplifications in order to speed-up prototyping and 1st iteration:

1. [[Single action|#single-action]]
2. [[Universal gesture|#universal-gesture]]
3. [[Right-hand only|#right-hand-only]]

### Single action
Only one action will be allowed when interacting with the presentation: `next-slide`. Namely, no other actions are allowed like for example: `prev-slide`, `restart`, `go-to-end`, etc.

### Universal gesture
Only one gesture (or sequence of gestures) will be associated to the `next-slide` action. Namely, users cannot customize the gesture for the action.

### Right hand only
The system will be designed for users wearing the gesture detection device on their right arm. Namely, no support for left-handed people.