# Preconditions of Spatial Navigation
_SpatNav Spec is too complicated, so we need to list up the preconditions for the spec._

- The default container is the document element of a browsing context’s document (not limited to the top-level browsing context) or a scroll container.
- The scrollable area is focusable.
- Candidates are focusable elements which are visible within the scrollport of a specific container.

## Points to be considered
- Does the spatnav container delegates focus to the element inside it?
- Do candidates need to consider the invisible focusable element within the spatnav container?

# Core Features of Spatial Navigation
## 1. Spatial focus navigation heuristic
  * Feature: The basic spatial navigation behavior supported by the browser.
## 2. Activating Spatial Navigation: 'spatial-navigation'
  * Feature: Make sure that spatial navigation works on the page.
  * Issue
    * Do we need 'deactive' feature?
    * If the browser supports spatial navigation, is this feature needed?
## 3. Creating container: 'spatnav-container'
  * Feature: Make the elements within a container take higher priority when searching the best candidate.
  * Issue
    * Do we need 'delegate focus' option for the container?
## 4. NavigationEvent
  * Feature: Fire before the arrow key triggers some _behavior (moving the focus, scrolling, nothing)_.
    * Moving the focus: `navbeforefocus`
    * Scrolling: `navbeforescroll`
    * Nothing: `navnotarget`

  * Purpose
    * Cover the edge cases of SpatNav heuristic
      * Using `navbeforescroll`: Move the focus directly to a candidate without scrolling. (But how?)
    * SpatNav customization      
      * Using `navnotarget`: When there is any candidate at the end of scroll, move the focus to the first element within the spatnav container. (related to the previously proposed "nav-loop")

## 5. JS API
  * Feature: Find the best candidate which will gain the focus.
  * Purpose
    * Cover the edge cases of SpatNav heuristic
    * SpatNav Navigation algorithm customization
       * Apply the other spatial focus navigation algorithm. (related to the previously proposed "nav-rule")

## Points to be considered
* Is there a way to move the focus directly to the invisible focusable within the scrollable spatanv container?