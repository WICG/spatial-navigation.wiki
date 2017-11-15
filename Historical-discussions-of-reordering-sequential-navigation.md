# Historical discussions of reordering sequential navigation

Whether and how authors should be provided tools to influence the order of sequential navigation has been brought up in many groups many times. This page is an attempt at documenting them, to save time when someone wants to research the topic. Contributions welcome.

For more context about the need for this, see https://github.com/WICG/spatial-navigation/issues/10

## 2017-11-08 CSSWG discussion
### Link
https://logs.csswg.org/irc.w3.org/css/2017-11-07/#e907534
### Summary
* Sequential and spatial navigation have significantly overlapping use cases. It seems likely that many situations for which reordering of sequential navigation has been described as desired would actually be better solved by having spatial navigation, so working on spatial navigation first seems like a reasonable way forward.
* Spatial navigation involves layout, so it is relevant for the CSS-WG, but it also involves more topics (DOM APIs, Components, A11y…), and therefore should be discussed in a forum distinct from the CSS-WG. WICG seems like a good host, at least initially.

## CSS-WG issue #1748 (Please add "tab-index" to CSS specification)
### Link
https://github.com/w3c/csswg-drafts/issues/1748
### Summary
This is a request to add `tab-index` to CSS, with discussion of the pros and cons and various examples. The discussion includes alternative [proposals for `nav-pre` and `nav-next`](https://github.com/w3c/csswg-drafts/issues/1748#issuecomment-323990372), or [`nav-order: strutural | visual`](https://github.com/w3c/csswg-drafts/issues/1748#issuecomment-324283133), as well as a proposal for the ability to scope indices to sub-trees with [something like `tab-index-group: isolate`](https://github.com/w3c/csswg-drafts/issues/1748#issuecomment-325258871). Yet another suggestion in that thread is for `tab-index: <signed number> | none;
tab-index-group: <signed number>;`

The [discussion also covers](https://github.com/tomhodgins) an existing polyfill of `nav-index` by its author.


## Add more here
### Link
https://example.com
### Summary
Lorem Ipsum…
