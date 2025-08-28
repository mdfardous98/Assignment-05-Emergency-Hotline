# Assignment-05-Emergency-Hotline

1. What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?
   
   Answer :::: Difference between: getElementById- Select a single element ID attribute.
getElementsByClassName- Select all element of same class selector. querySelector- Select first element of a class attribute. querySelectorAll- Select all element of matches class selector.

2. How do you create and insert a new element into the DOM?
   Answer::: I will use the createElement method to create a new HTML element. Such as
                  const newDiv = document.createElement('div'). 
Then I will select a parent element to keep the newly created element inside that parent. Like
                 const newDivContainer = document.getElementById('section1'). 
Then I will add the new div to this parent container using the appendChild method. 
                 newDivContainer.appendChild(newDiv).
 Using these steps I can create and insert a new element into the DOM.

3. What is Event Bubbling and how does it work?
   Answer:::Event bubbling in HTML means that when an event happens on an element, it first runs on that element, then moves up to its parent, and continues up through the ancestors until it reaches the document or window.

4. What is Event Delegation in JavaScript? Why is it useful?
  Answer::: Event delegation means handling events on a parent element instead of each child. If all children need the same event. Atach one handler to the parent and use (event.target) to know which child triggered it. This saves code and also works for dynamically added elements.

5. What is the difference between preventDefault() and stopPropagation() methods?
    Answer:::
             1. preventDefault() It is stop default action one an element from happening .not a stop event bubbling.
              2. stopPropagation() It is stop the parent element bubbling.Not stop default Action.
