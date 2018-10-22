Test page: https://wicg.github.io/spatial-navigation/demo/sample/heuristic_input_elements.html
<table>
  <tr>
    <td align="center">Element type</td>
    <td align="center">Control type</td>
    <td align="center">Guideline</td>
  </tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'date', 'datetime', 'month', 'week', 'time')</td>
    <td align="center">spinner control</td>
    <td>

* Entering the focus to the element
  - The focus moves to the closet input field in the direction.
  - If we assume that the input element is implemented as 
    UA-defined shadow dom, the shadow host doesn't gain the focus 
   and the focus moves directly to the shadow root.

* Moving the focus inside the element
  - Pressing the left-arrow key or right-arrow key
    - The focus moves the closet input field in the direction
    - If there is no more input field for the focus to move, 
        the focus moves to the shadow host.

  - Pressing the up-arrow key or down-arrow key
    - The focus remains at the same input field, and the arrow key
      works for selecting the value of it.
    </td>
  </tr>
 <tr></tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'number')</td>
    <td align="center">cursor control</td>
    <td>

* Entering the focus to the element
  - The whole existing text in the element is selected and 
    the focus moves to it.

* Moving the focus inside the element
  - Pressing the left-arrow key or right-arrow key
    - The focus moves the closet input field in the direction.
    - If there is no more input field for the focus to move, 
        the focus moves to the shadow host.
  - Pressing the up-arrow key or down-arrow key
    - The focus remains at the same input field, and the arrow key
      works for selecting the value of it.
    </td>
  </tr>
<tr></tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'text', 'email', 'search', 'tel', 'url')</td>
    <td align="center">cursor control</td>
    <td>

* Entering the focus to the element
 - The whole existing text in the element is selected and 
    the focus moves to it.

* Moving the focus inside the element
  - Pressing the left-arrow key
    - If the whole text is selected, the cursor moves the start position
       of the text.
       Otherwise, the cursor moves to the left.
    - If the cursor is at the start position of the text,
        the focus moves to the shadow host.
 - Pressing the right-arrow key
    - If the whole text is selected, the cursor moves the end position
       of the text.
       Otherwise, the cursor moves to the right.
    - If the cursor is at the end position of the text,
        the focus moves to the shadow host.
 - Pressing the up-arrow key
    - If the whole text is selected or the cursor is at the end position of the text, 
       the focus moves the start position of the text.
    - If the cursor is at the start position of the text, 
       the focus moves to the shadow host.
 - Pressing the down-arrow key
    - If the whole text is selected or the cursor is at the start position of the text, 
       the focus moves the end position of the text.
    - If the cursor is at the end position of the text, 
       the focus moves to the shadow host.
    </td>
  </tr>
<tr></tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'number')</td>
    <td align="center">cursor and spinner control</td>
    <td>

* Entering the focus to the element
 - The whole existing text in the element is selected and 
    the focus moves to it.

* Moving the focus inside the element
  - Pressing the left-arrow key
    - If the whole text is selected, the cursor moves the start position
       of the text.
       Otherwise, the cursor moves to the left.
    - If the cursor is at the start position of the text,
        the focus moves to the shadow host.
 - Pressing the right-arrow key
    - If the whole text is selected, the cursor moves the end position
       of the text.
       Otherwise, the cursor moves to the right.
    - If the cursor is at the end position of the text,
        the focus moves to the shadow host.
 - Pressing the up-arrow key
    - If the whole text is selected, the focus moves the start position of the text.
    - From the existing number in the text, the number increases.
 - Pressing the down-arrow key
    - If the whole text is selected, the focus moves the end position of the text.
    - From the existing number in the text, the number decrease.
    </td>
  </tr>
<tr></tr>
  <tr>
    <td align="center">HTMLTextArea</td>
    <td align="center">cursor control</td>
    <td>

* Entering the focus to the element
 - The whole exsiting text in the element is selected and 
    the focus moves to it.

* Moving the focus inside the element
  - Pressing the left-arrow key
    - If the whole text is selected, the cursor moves the start position
       of the text of the first line.
       Otherwise, the cursor moves to the left.
    - If the cursor is at the start position of the text of the first line,
        the focus moves to the shadow host.
    - If the cursor is at the start position of the text of the nth(n > 1) line,
        the focus moves to the end position of the (n-1)th line.
 - Pressing the right-arrow key
    - If the whole text is selected, the cursor moves the end position
       of the text of the last line.
       Otherwise, the cursor moves to the right.
    - If the cursor is at the start position of the text of the first line,
        the focus moves to the shadow host.
    - If the cursor is at the start position of the text of the nth(n > 1) line,
        the focus moves to the end position of the (n-1)th line.
 - Pressing the up-arrow key
    - If the whole text is selected or the cursor is at the end position of the text, 
       the focus moves the start position of the text of the first line.
    - If the cursor is at the start position of the text of the nth(n > 1) line,
       the focus moves to the start position of the text of the (n-1)th line.
    - If the cursor is at the start position of the text of the first line,
       the focus moves to the shadow host.
 - Pressing the down-arrow key
    - If the whole text is selected or the cursor is at the start position of the text, 
       the focus moves the end position of the text of the last line.
    - If the cursor is at the end position of the text of the nth(n >= 1) line,
       the focus moves to the end position of the text of the (n+1)th line.
    - If the cursor is at the end position of the text of the last line,
       the focus moves to the shadow host.
    </td>
  </tr>
 <tr></tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'range')</td>
    <td align="center">slider control</td>
    <td>

* Entering the focus to the element
 - The focus moves to the slider box.

* Moving the focus inside the element
 - Pressing the left-arrow key or the up-arrow key
    - If the slider box is at the position of the min value, 
      the focus moves to the shadow host.
      Otherwise, the slider box moves to the left.
 - Pressing the right-arrow key or the down-arrow key
    - If the slider box is at the position of the max value, 
      the focus moves to the shadow host.
      Otherwise, the slider box moves to the right.
    </td>
  </tr>
 
<tr></tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'radio')</td>
    <td align="center">group focus control</td>
    <td>

* Entering the focus to the element
 - The focus moves to the first item of the radio group.

* Moving the focus inside the element
 - Pressing the arrow keys
     - The focus moves to the closet item inside the  radio group
       in the corresponding direction.
    - If there is no more item for the focus to move, 
       the focus moves to the closet element outside the radio group
       in the corresponding direction.
 - Note: Pressing the arrow keys doesn't work for the selecting the item.
             (The space or enter key may work for the selection.)
    </td>
  </tr>
<tr></tr>
  <tr>
    <td align="center">HTMLDataListElement</td>
    <td align="center">drop down control</td>
    <td>

* Entering the focus to the element
 - The focus moves to the shadow host of the element.

* Moving the focus inside the element
  - NOTE: Pressing the enter key opens the drop down list.
  - Pressing the left-arrow key or the right-arrow key
    - If the drop down list is being opened, 
        the focus moves to the shadow host and the list is closed.
       Otherwise, NaN.
 - Pressing the up-arrow key
    - If the drop down list is being opened, 
        the focus moves to the item in the list in the corresponding direction.
       Otherwise, the focus moves to the closet element
       in the corresponding direction.
    - If the focus reaches to the first item in the list, 
       the list is closed and the focus moves to the shadow host.
 - Pressing the down-arrow key
    - If the drop down list is being opened, 
        the focus moves to the item in the list in the corresponding direction.
       Otherwise, the focus moves to the closet element
       in the corresponding direction.
    - If the focus reaches to the last item in the list, 
       the list is closed and the focus moves to the shadow host.
    </td>
  </tr>
<tr></tr>
  <tr>
    <td align="center">HTMLSelectElement, HTMLOptGroup</td>
    <td align="center">drop down control</td>
    <td>

* Entering the focus to the element
 - The focus moves to the shadow host of the element.

* Moving the focus inside the element
  - NOTE: Pressing the enter key opens the drop down list.
  - Pressing the left-arrow key or the right-arrow key
    - If the drop down list is being opened, 
        the focus moves to the shadow host and the list is closed.
       Otherwise, NaN.
 - Pressing the up-arrow key
    - If the drop down list is being opened, 
        the focus moves to the item in the list in the corresponding direction.
       Otherwise, the focus moves to the closet element
       in the corresponding direction.
    - If the focus reaches to the first item in the list, 
       the list is closed and the focus moves to the shadow host.
 - Pressing the down-arrow key
    - If the drop down list is being opened, 
        the focus moves to the item in the list in the corresponding direction.
       Otherwise, the focus moves to the closet element
       in the corresponding direction.
    - If the focus reaches to the last item in the list, 
       the list is closed and the focus moves to the shadow host.
    </td>
  </tr>
</table>