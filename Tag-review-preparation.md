Hello TAG！

I'm requesting a TAG review of:

  - Name: Spatial Navigation
  - Specification URL: https://wicg.github.io/spatial-navigation/
  - Explainer, Requirements Doc, or Example code: 
    * [explainer](https://wicg.github.io/spatial-navigation/explainer.html)
    * [Overview section in the spec](https://wicg.github.io/spatial-navigation/#overview)
    * Several examples in the spec, including sample code [in the api section](https://wicg.github.io/spatial-navigation/#js-api)
    * [Polyfill](https://github.com/WICG/spatial-navigation/tree/master/polyfill) (this is early stage, has bugs, and is not fully spec compliant yet. We do not request a review of the polyfill, but it may be useful to try things out).
    * [Demo page using the polyfill](https://wicg.github.io/spatial-navigation/demo/blog/)
  - Tests: just starting, [there a few tests in our wicg repo](https://github.com/WICG/spatial-navigation/tree/master/tests). Will submit to WPT later.
  - Primary contacts: @frivoal &amp; @jihyerish

Further details (optional):

  - Relevant time constraints or deadlines: No strict deadline, but speedy feedback appreciated. 

  - [ ] I have read but **not yet** filled out the [Self-Review Questionnare on Security and Privacy](https://www.w3.org/TR/security-privacy-questionnaire/).

    Known issues:
    * https://github.com/WICG/spatial-navigation/issues/28
    * https://github.com/WICG/spatial-navigation/issues/58
  - [X] I have reviewed the TAG's [API Design Principles](https://w3ctag.github.io/design-principles/)
    * Open issue about 3.1 https://github.com/WICG/spatial-navigation/issues/60
    * Not following advice from [3.2](https://w3ctag.github.io/design-principles/#events-are-for-notification), in favor of this sentence from the DOM spec:

      > Apart from signaling, events are sometimes also used to let an application control what happens next in an operation. For instance as part of form submission an event whose type attribute value is "submit" is dispatched. If this event’s preventDefault() method is invoked, form submission will be terminated.

      Can consider alternative approaches, but we think the current design makes sense in this case. If you disagree, please give an example of what would be better (including how it would work with the examples in the spec).

You should also know that...

The spec isn't complete yet, so this is more of an opportunity to review the proposed API.
Unless someone raises a big issue, high level design is complete. Polyfill implementation started. Details still need more work, and native implementation is not started yet (but we will start lobbying for that soon). In other words, big changes are still possible at this stage, but it will soon start getting more expensive.

We'd prefer the TAG provide feedback as (please select one):

  - [X] open issues in our Github repo for each point of feedback
  - [ ] open a single issue in our Github repo for the entire review
  - [ ] leave review feedback as a comment in this issue and @-notify [github usernames]