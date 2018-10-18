<table>
  <tr>
    <td align="center">Element type</td>
    <td align="center">Control type</td>
    <td align="center">Guideline</td>
  </tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'date')</td>
    <td align="center">spinner control</td>
    <td>
      <p>

* Entering the focus to the element
  - The focus moves to the closet input field in the direction.
  - If we assume that the input element is implemented as 
    UA-defind shadow dom, the shadow host doesn't gain the focus 
   and the focus moves directly to the shadow root.

* Moving the focus inside the element
  - Pressing the left-arrow key or right-arrow key
    - The focus moves the closet input field in the direction
    - If there is no more input field for the focus to move, 
        the focus moves to the shadow host.

  - Pressing the up-arrow key or down-arrow key
    - The focus remains at the same input field, and the arrow key
      works for selecting the value of it.
      </p>
    </td>
  </tr>
  <tr>
    <td align="center">HTMLInputElement (type = 'number')</td>
    <td align="center">carot control</td>
    <td>
      <p>

* Entering the focus to the element
  - The whole exsiting text in the element is selected and 
    the focus moves to it.

* Moving the focus inside the element
  - Pressing the left-arrow key or right-arrow key

    i. The focus moves the closet input field in the direction.

    ii. If there is no more input field for the focus to move, 
        the focus moves to the shadow host.
  - Pressing the up-arrow key or down-arrow key
    - The focus remains at the same input field, and the arrow key
      works for selecting the value of it.

      </p>
    </td>
  </tr>
</table>
