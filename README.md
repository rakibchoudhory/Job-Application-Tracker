# 1. What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?

---> getElementById() → Selects only one element by its unique id.

---> getElementsByClassName() → Selects all elements with the same class name. It returns a live HTMLCollection.

---> querySelector() → Selects the first element that matches a CSS selector.

---> querySelectorAll() → Selects all elements that match a CSS selector. It returns a static NodeList.


# 2. How do you create and insert a new element into the DOM?


First, use document.createElement() to create a new element.
Then, use appendChild() or append() to insert it into the DOM.

# 3. What is Event Bubbling? And how does it work?


Event bubbling is a process where an event starts from the target element and then moves up to its parent elements.

It works from the child element to the parent element in the DOM.


# 4. What is Event Delegation in JavaScript? Why is it useful?

Event delegation is a technique where we add one event listener to a parent element instead of many child elements.

It is useful because it improves performance and works for dynamically added elements.

# 5. What is the difference between preventDefault() and stopPropagation() methods?

--> preventDefault() stops the default action of an element (like form submit or link click).

--> stopPropagation() stops the event from bubbling to parent elements.