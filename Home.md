![css盒模型](https://github.com/succ123/CSSAbstract/blob/master/imgs/boxdim.png)
### box-sizing
* content-box
* border-box
### background-clip 
* when border-color 有透明度需要注意[demo](http://htmlpreview.github.io/https://github.com/succ123/CSSAbstract/blob/master/demos/boxModel.html)
### set percent value of margin and padding
* refer to width of containing block
* margin-top and margin-bottom have no effect on non-replaced inline elements.
### containing block  
* If the element's position is 'relative' or 'static', the containing block is formed by the content edge of the nearest block container ancestor box(display:block, bfc);   
* If the element has 'position: fixed', the containg block is established by the viewport。  
* If the element has 'position: absolute', the containing block is established by nearest ancestor with a 'position' of 'absolute' , 'relative' or 'fixed', in the following way  
  * In the case that the ancestor is an inline element, the containing block is the bounding box  around the padding boxes of the first and the last inline boxes generated for that element.  
  * Otherwise, the containing block is formed by the padding edge of the ancestor.   
* If there is no such ancestor, the containing block is the initial containing block, in which the root element lives in.(viewport UA-dependent.  root element, each element has exactly one parent, with the exception of the root element, which has none). 
### calculating widths and margins
* Inline, non-replaced elements
  * The 'width' property does not apply. A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'.
* Inline, replaced elements
  * A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'.
  * If 'height' and 'width' both have computed values of 'auto' and the element also has an intrinsic width, then that intrinsic width is the used value of 'width'.
* Block-level, non-replaced elements in normal flow
  * 'margin-left' + 'border-left-width' + 'padding-left' + 'width' + 'padding-right’ + 'border-right-width' + 'margin-right' = width of containing block.
  * if 'width' is set to 'auto', any other 'auto' values become '0' and width follows from the resulting equality;
  * if both 'margin-left' and 'margin-right' are auto, their used values are equal. This horizontally centers teh element with respect to the edges of the containing block.
* Floating, non-replaced elements
  * If 'margin-left', or 'margin-right' are computed as 'auto', their used value is '0'.
  * If 'width' is computed as 'auto', the used value is the "shrink-to-fit" width.(Then the shrink-to-fit width is: min(max(preferred minimum width, available width), preferred width).)
* height 
  * When specifies a percentage height. The percentage is calculate with respect to the height of the generated box's containing block.If the height of the containing block is not specified explicitly(i.e., it depends on content height), and this element is not absolutely positioned, the value computes to 'auto'.
  * In addition, if the element has any floating descendants whose bottom margin edge is below the element's bottom content edge, then the height is increased to include those edges. Only floats that participate in this block fomatting context are taken into account, e.g., floats inside absoutely positioned descendants or other floats are not,
  * For absolutely positioned elements, the used values of the vertical dimensions must statisty this constraint:'top'+'margin-top'+'border-top-width'+'padding-top'+'height'+'padding-bottom'+'border-bottom-width+'bottom'+  'margin-bottom' = height of containing block;If 'height' is auto and one of 'top' and 'bottom' or both is auto ,the apply rules below;
  * If it only has inline-level children, the height is the distance between the top of the topmost line box and the bottom of the bottommost line box.
  * If it has block-level children, the height is the distance between the top margin-edge of the topmost block-level child box and the bottom of margin-edge of the bottommost block-level child box.(A block container box either contains only block-level boxes or establishes an inline formatting context and thus contains only inline-level boxes. ----from 9.2.1)

