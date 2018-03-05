# Preconditions of spatial navigation
_SpatNav Spec is too complicated, so we need to list up the preconditions for the spec._

- The default container is the document element of a browsing context’s document (not limited to the top-level browsing context) or a scroll container.
- Scrollable area is focusable.
- Candidates are focusable elements within the certain container.

## Points to be considered
- Does the spatnav container delegates focus to the element inside it?
- ...